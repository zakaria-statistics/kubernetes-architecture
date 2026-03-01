# Kubernetes Architecture: Administration + Development Stack (ASCII Diagrams)

This document maps Kubernetes from two angles:
- Administration stack: cluster operators, platform engineers, SRE, security.
- Development stack: app developers from code to running workloads.

It focuses on:
- Components and responsibilities.
- How components interact.
- What creates what.
- What each element needs.
- End-to-end examples across the full delivery path.

---

## 1) System Topology (Bird's-Eye View)

```text
+--------------------------------------------------------------------------------------+
|                                People and Automation                                 |
|                                                                                      |
|  Developer ----kubectl/helm----+                                                     |
|                                 |                                                     |
|  Cluster Admin ----kubectl/iac--+--> [ kube-apiserver ] <---- GitOps Controller     |
|                                 |              |                       ^              |
|  CI Pipeline ---- image push -->|              v                       |              |
|                to registry      |           [ etcd ]              config repo         |
+--------------------------------------------------------------------------------------+
                                  |
                                  | watch/apply/schedule/reconcile
                                  v
+--------------------------------------------------------------------------------------+
|                                    Control Plane                                     |
|                                                                                      |
| [ kube-apiserver ] <--> [ Admission Chain ]                                          |
|       ^    ^    ^                                                                    |
|       |    |    +---- [ kube-scheduler ]                                             |
|       |    +--------- [ kube-controller-manager ]                                    |
|       +-------------- [ cloud-controller-manager ]                                   |
+--------------------------------------------------------------------------------------+
                                  |
                                  | pod specs / bindings / status
                                  v
+--------------------------------------------------------------------------------------+
|                                     Worker Nodes                                     |
|                                                                                      |
|  Node A                                   Node B                                     |
|  +----------------------------------+      +----------------------------------+      |
|  | kubelet <-> container runtime    |      | kubelet <-> container runtime    |      |
|  | kube-proxy or eBPF dataplane     |      | kube-proxy or eBPF dataplane     |      |
|  | CNI plugin, CSI node plugin      |      | CNI plugin, CSI node plugin      |      |
|  | Pods                              |      | Pods                              |      |
|  +----------------------------------+      +----------------------------------+      |
+--------------------------------------------------------------------------------------+

External/Platform Services:
- Registry: images for pod startup.
- CoreDNS: service and pod name resolution.
- Ingress/Gateway controller: north-south HTTP/TCP entry.
- Load balancer: external frontend.
- Storage backend: volumes via CSI.
- Metrics/logging/tracing: operations feedback loop.
```

---

## 2) Administration Stack

### 2.1 Ownership and Control Areas

```text
Admin / Platform Engineering owns:

  [ Provisioning ] ---> clusters, node pools, networking, storage classes
  [ Security ] -----> RBAC, PSA (Pod Security Admission), admission policy, secret policy
  [ Multi-tenancy ] -> namespaces, quotas, limits, network segmentation
  [ Reliability ] --> backups, DR, upgrades, capacity planning
  [ Observability ] -> metrics, logs, traces, alerting, runbooks
  [ Policy as Code ] -> OPA/Gatekeeper/Kyverno constraints

Applied into Kubernetes API objects:

  +----------------------+     +--------------------+
  | Namespace            |     | ResourceQuota      |
  | LimitRange           |     | Role/RoleBinding   |
  | NetworkPolicy        |     | PSA labels (enforce|
  |                      |     |   /audit/warn)     |
  | StorageClass         |     | IngressClass       |
  | PodDisruptionBudget  |     | Audit policies     |
  | CRD + Operators      |     | ValidatingAdmission|
  |                      |     |   Policy (CEL)     |
  +----------------------+     +--------------------+
```

### 2.2 Control Plane Internals

```text
                           +----------------------+
                           |    kube-apiserver    |
                           +----------+-----------+
                                      |
                                      v
                          +-----------+-----------+
                          |     etcd cluster      |
                          | (odd quorum: 3 or 5)  |
                          | leader election, Raft  |
                          | losing quorum = cluster|
                          |   down for writes      |
                          +-----------+-----------+

Controllers and schedulers watch API state via informers:
  (they do NOT watch etcd directly — they watch the API server
   via HTTP long-poll and cache state locally using SharedInformers.
   This indirection adds eventual consistency but protects etcd.)

Leader election (via Lease objects):
  - kube-controller-manager and kube-scheduler run HA with
    leader election using Lease objects in kube-system.
  - Only the leader instance is active; others are standby.
  - If the leader fails to renew its Lease, another takes over.

Controllers and schedulers watch API state:

  kube-controller-manager watches objects and reconciles:
    - Deployment -> ReplicaSet -> Pod
    - Job/CronJob -> Pod
    - Service -> EndpointSlice
    - PV/PVC binding
    - Node lifecycle (shared with cloud controller in cloud envs)

  kube-scheduler watches unscheduled pods:
    - picks node based on resources, constraints, affinity, taints/tolerations
    - writes binding back to API

  cloud-controller-manager (if cloud):
    - node addresses and zone/region topology labels
    - cloud routes for pod CIDR
    - Service type: LoadBalancer -> provisions external IP via cloud API
    - node lifecycle: detects deleted VMs and removes Node objects
    - this is WHY Service type: LoadBalancer actually gets an external IP

API request pipeline (full):
  request
    -> API Priority and Fairness (APF)     # protects API server from overload
       (flow schemas + priority levels      # queues and rate-limits by caller type)
    -> authn
    -> authz
    -> mutating admission webhooks
       (+ ValidatingAdmissionPolicy / CEL   # native alternative to webhook validation
          since 1.28 GA)
    -> object schema defaulting
    -> validating admission webhooks
    -> persist to etcd
```

### 2.3 Admin Example: Multi-Tenant Namespace Bootstrap

```text
Admin action sequence

1) apply namespace + quota + limits + RBAC + baseline NetworkPolicy
2) API server authenticates/authorizes request
3) admission validates policies
4) objects persisted in etcd
5) tenant team can deploy only within bounded namespace

ASCII sequence:

Admin
  |
  | kubectl apply -f tenant-bootstrap/
  v
kube-apiserver --> admission --> etcd
       ^                          |
       +----- created objects <---+

Created objects (example):
- Namespace/team-a
- ResourceQuota/team-a-quota
- LimitRange/default
- Role + RoleBinding (least privilege)
- NetworkPolicy/default-deny + explicit allow rules
```

---

## 3) Development Stack

### 3.1 Code-to-Cluster Delivery Path

```text
Developer path (typical GitOps model)

  [Code Commit]
       |
       v
  [CI: test/build/scan]
       |
       +--> push image ------------------> [Container Registry]
       |
       +--> update manifests/helm values -> [Config Repo]
                                              |
                                              v
                                       [GitOps Controller]
                                              |
                                              v
                                       [kube-apiserver]
                                              |
                                              v
                           [Controllers create workload children]
                                              |
                                              v
                                       [Scheduler binds pods]
                                              |
                                              v
                                  [kubelet starts containers]
                                              |
                                              v
                                        [Running Pods]
```

### 3.2 What Creates What (Object Lineage)

```text
Deployment
  -> ReplicaSet  (ownerRef -> Deployment)
      -> Pod     (ownerRef -> ReplicaSet)
          -> Container(s)

  ownerReferences enable cascading garbage collection:
    delete Deployment -> GC deletes RS -> GC deletes Pods
  Finalizers can block deletion (e.g. foregroundDeletion finalizer
    waits for children to be deleted before removing the parent).

StatefulSet
  -> Pod-0, Pod-1, ...  (ordered, stable identity)
  -> volumeClaimTemplates
      -> PVC(s)           (NOT garbage-collected by default on
          -> PV(s)          StatefulSet deletion — data preserved)
              via StorageClass/CSI

CronJob
  -> Job  (ownerRef -> CronJob)
      -> Pod(s)

Service
  -> EndpointSlice (selected ready pods)

Ingress (legacy, still widely used)
  -> routes to Service via host/path rules

Gateway API (CNCF graduated, successor to Ingress)
  -> GatewayClass -> Gateway -> HTTPRoute / GRPCRoute / TLSRoute / TCPRoute
  -> routes to Service
  -> more expressive: header matching, request mirroring, traffic splitting
  -> role-oriented: infra provider owns GatewayClass, admin owns Gateway,
     developer owns *Route

HPA
  -> scales Deployment/StatefulSet replica count (horizontal)

VPA (Vertical Pod Autoscaler)
  -> adjusts pod resource requests/limits (vertical)
  -> complementary to HPA, not a replacement
```

### 3.3 What Pods Need at Runtime

```text
[Pod] requires:
  - image from registry
  - node capacity (cpu/memory)
  - container runtime (containerd/CRI-O)
  - network via CNI
  - DNS via CoreDNS
  - identity via ServiceAccount token
  - config via ConfigMap
  - secrets via Secret
  - optional persistent storage via PVC -> PV -> CSI -> storage backend

Dependency chain:

Pod
 |- needs image -----------> Registry
 |- needs network ---------> CNI dataplane
 |- needs service routing -> kube-proxy/eBPF + Service + EndpointSlice
 |- needs discovery -------> CoreDNS
 |- needs storage ---------> PVC -> PV -> CSI -> backend
 |- needs identity --------> ServiceAccount + RBAC
```

---

## 4) API + Reconciliation Path

### 4.1 Request to Running Pod (Detailed)

```text
Developer
  |
  | apply Deployment + Service
  v
kube-apiserver
  |
  +-> Authn/Authz checks
  |
  +-> Mutating/Validating admission
  |
  +-> Persist desired state in etcd
  |
  +-> Controller manager notices new Deployment
       |
       +-> creates ReplicaSet
            |
            +-> creates Pod spec(s)
                  |
                  +-> Scheduler binds Pod to node
                        |
                        +-> kubelet on target node starts pod
                              |
                              +-> runtime pulls image and starts containers
                              +-> CNI configures networking
                              +-> probes pass
                              +-> pod status=Running, ready=true
```

### 4.2 Continuous Reconciliation

```text
+--------------------+        watch         +--------------------------+
| Desired state      | -------------------> | Controllers/Scheduler    |
| in etcd (API objs) |                      | compare desired vs actual|
+---------+----------+                      +------------+-------------+
          ^                                              |
          |                                              v
          +------------------- update status / actions --+
                                   create/update/delete

Loop never stops. Drift or failures trigger correction attempts.
```

---

## 5) Networking Architecture and Request Paths

### 5.1 North-South + East-West Traffic

```text
North-South (outside to inside):

Internet Client
    |
    v
Load Balancer (or NodePort)
    |
    v
Ingress Controller / Gateway API implementation
    |  (Ingress: host/path routing, basic TLS)
    |  (Gateway API: richer matching, traffic splits, role-based ownership)
    v
Service (ClusterIP)
    |
    v
EndpointSlice -> selected Pod(s)
    (topology-aware hints can prefer same-zone endpoints
     to reduce cross-zone latency/cost)

East-West (inside cluster):

Pod A ---> Service B ---> Pod B
  |                         |
  +---- DNS lookup ---------+

Service mesh overlay (optional — Istio, Linkerd, Cilium mesh):
  Sidecar or ambient proxy intercepts pod traffic:
  Pod A -> sidecar/proxy -> mTLS -> sidecar/proxy -> Pod B
  Adds: mTLS, retries, circuit breaking, observability, traffic policy.
  Sidecars are injected via mutating admission webhook during pod creation.

Enforcement overlays:
- NetworkPolicy can allow/deny pod ingress/egress (L3/L4)
- CNI plugin implements dataplane behavior
- Service mesh policies add L7 enforcement (HTTP method, path, headers)
```

### 5.2 End-to-End Request Example

```text
User requests: HTTPS /checkout

User
 -> External LB
 -> Ingress Controller
 -> Service frontend
 -> frontend Pod
 -> Service api
 -> api Pod
 -> Service db
 -> db Pod
 <- query result
 <- API response
 <- frontend response
 <- User sees page
```

---

## 6) Storage Architecture and Data Path

### 6.1 PVC/PV/CSI Relationships

```text
Developer defines:
  PVC (size, access mode, storage class)

Kubernetes + CSI:
  PVC -> StorageClass -> CSI provisioner -> PV -> backend volume

Runtime:
  Pod references PVC
    -> kubelet asks CSI node plugin to mount volume
    -> container sees mounted filesystem/device
```

### 6.2 StatefulSet Storage Example

```text
StatefulSet "postgres" with volumeClaimTemplates

StatefulSet controller creates:
  postgres-0 Pod + data-postgres-0 PVC
  postgres-1 Pod + data-postgres-1 PVC

Each PVC binds a distinct PV.
Each Pod keeps stable identity + stable volume.

Sequence:
apply StatefulSet
  -> API persist
  -> controller creates pod/pvc pair
  -> scheduler binds pod
  -> kubelet + CSI attach/mount
  -> pod starts with persistent data
```

---

## 7) Security Architecture (Admin + Dev Responsibilities)

```text
API request security chain:

Subject (human/service)
  -> Authentication (who are you?)
       client certs, bearer tokens, OIDC, service account tokens
  -> Authorization (are you allowed?)
       RBAC (primary), Webhook, Node authorizer
  -> Admission controls (is spec compliant?)
       Mutating webhooks (e.g. sidecar injection, defaults)
       ValidatingAdmissionPolicy (CEL-based, native since 1.28 GA)
       Validating webhooks (OPA/Gatekeeper, Kyverno, custom)
  -> Persist object

Pod Security Admission (PSA):
  Namespace-level enforcement via labels:
    pod-security.kubernetes.io/enforce: restricted|baseline|privileged
    pod-security.kubernetes.io/audit: ...
    pod-security.kubernetes.io/warn: ...
  Replaces removed PodSecurityPolicy (removed since 1.25).

Pod runtime security chain:

ServiceAccount token (projected, time-bound, audience-bound since 1.22+)
  -> RBAC permissions for in-cluster API calls
  -> old long-lived Secret-based tokens deprecated — use projected tokens

Network security chain:

NetworkPolicy
  -> limits pod ingress/egress (L3/L4)
  -> requires CNI that supports NetworkPolicy (Calico, Cilium, etc.)

Data security chain:

Secret handling + etcd encryption at rest + restricted RBAC access
  + external secret operators (Vault, cloud KMS integrations)
```

Split of duties:
- Admin enforces boundaries: RBAC, admission, pod security, network defaults, audit, secret strategy.
- Developer conforms workload: non-root where possible, minimal privileges/capabilities, secure images, no hardcoded secrets.

---

## 8) Observability and Operations Feedback Loop

```text
Sources:
  Pods, Nodes, Control Plane

Pipelines:
  Metrics -> TSDB/Prometheus -> alerts/dashboards
  Logs    -> log pipeline/store -> search/correlation
  Traces  -> OTel collector -> trace backend

Operational loop:

Telemetry -> Alert -> On-call/SRE -> Diagnose -> Action (scale/fix/rollback)
           -> apply change through API/GitOps -> observe again
```

---

## 9) Object Matrix: Who Creates, Needs, and Uses

| Object / Component | Usually Created By | Needs / Depends On | Used By |
|---|---|---|---|
| Namespace | Admin / IaC | API access, tenant model | All namespaced resources |
| Deployment | Developer / GitOps | Pod template, selector, image | Deployment controller |
| ReplicaSet | Deployment controller | Deployment spec | ReplicaSet controller |
| Pod | RS/Job/StatefulSet controller | Node capacity, image, CNI, SA | kubelet, runtime, Service routing |
| Service | Developer / Platform | Selector or endpoints | kube-proxy/eBPF, clients, DNS |
| EndpointSlice | EndpointSlice controller | Ready pod endpoints | service routing layer |
| Ingress/HTTPRoute | Developer / Platform | Ingress/Gateway controller | external traffic path |
| ConfigMap | Developer / Platform | Namespace and API permissions | pods as env/files |
| Secret | Developer / Platform / secret operator | access controls, encryption policy | pods/controllers |
| ServiceAccount | Auto/default or explicit | RBAC bindings | pod identity |
| Role/ClusterRole | Admin | policy intent | role bindings |
| RoleBinding/ClusterRoleBinding | Admin | role + subject | API authorization |
| NetworkPolicy | Admin/Sec/Dev | CNI policy support | pod traffic enforcement |
| PVC | Developer/StatefulSet | StorageClass/quota | pod volume mount |
| PV | CSI/static admin | storage backend | bound PVC |
| StorageClass | Admin | CSI provisioner | dynamic PV provisioning |
| HPA | Dev / Platform | metrics availability | workload replica count |
| Job | Developer / Platform | pod template | job controller |
| CronJob | Developer / Platform | schedule + job template | cronjob controller |
| PodDisruptionBudget | Dev / Platform | Deployment/StatefulSet target | drain/eviction logic |
| Lease | System (leader election) | kube-system namespace | controller-manager, scheduler HA |
| GatewayClass | Infra provider | gateway controller impl | Gateway objects |
| Gateway | Admin / Platform | GatewayClass | HTTPRoute/GRPCRoute |
| HTTPRoute | Developer | Gateway + Service backend | gateway controller routing |
| RuntimeClass | Admin | OCI runtime handler on nodes | pod spec (runtimeClassName) |
| ValidatingAdmissionPolicy | Admin | CEL expressions | API admission chain |

---

## 10) Full Example: Commit to Production and Rollback

Example app: `store` with frontend + api + postgres, delivered by GitOps.

### 10.1 Commit to Live Traffic

```text
Developer commit
  -> PR + tests
  -> CI build/scan
  -> push image: registry/store-api:v2.4.1
  -> update Helm/Kustomize image tag in config repo
  -> GitOps sync applies manifests
  -> API stores desired state
  -> Deployment creates new ReplicaSet
  -> scheduler places pods
  -> kubelet starts pods
  -> readiness passes
  -> EndpointSlice includes new pods
  -> Service routes traffic to ready pods
  -> Ingress serves new version
```

### 10.2 Rollback Path

```text
Alert: error rate/SLO breach
  -> SRE checks dashboards/logs/traces
  -> identify bad release
  -> rollback method:
       a) git revert config commit (GitOps)
       b) kubectl rollout undo deployment/store-api
  -> previous ReplicaSet scales back up
  -> traffic shifts to stable pods
```

### 10.3 Concrete Resource Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: store-api
  namespace: team-store
spec:
  replicas: 3
  selector:
    matchLabels:
      app: store-api
  template:
    metadata:
      labels:
        app: store-api
    spec:
      serviceAccountName: store-api
      containers:
      - name: api
        image: registry.example.com/store-api:v2.4.1
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: store-api-config
        - secretRef:
            name: store-api-secret
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "1"
            memory: "1Gi"
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: store-api
  namespace: team-store
spec:
  selector:
    app: store-api
  ports:
  - port: 80
    targetPort: 8080
```

Creation/dependency chain for this example:
1. Admin prepares namespace boundaries, RBAC, quotas, policies.
2. CI publishes image and updates desired manifests.
3. GitOps applies Deployment + Service.
4. Controllers create ReplicaSet + Pods.
5. Scheduler binds pods to nodes.
6. kubelet + runtime start containers; CNI wires networking.
7. Readiness passes; endpoint list updates.
8. Service + ingress route live traffic.

---

## 11) Practical Checklists by Layer

### Admin Checklist
- Control plane HA and etcd backup/restore tested (etcd quorum health monitored).
- RBAC least privilege and periodic review.
- Pod Security Admission enforced (baseline or restricted per namespace).
- ValidatingAdmissionPolicy (CEL) or webhook policies for org constraints.
- Default deny NetworkPolicy strategy per namespace.
- PodDisruptionBudgets defined for critical workloads (safe drains/upgrades).
- Storage and backup policy aligned to RPO/RTO.
- Upgrade playbooks tested with version skew checks (N-1 kubelet policy).
- Metrics/logging/tracing with actionable alerts.
- API Priority and Fairness configured to protect control plane from overload.
- Lease-based leader election verified for controller-manager and scheduler HA.
- Ephemeral containers enabled for live debugging (`kubectl debug`).

### Developer Checklist
- Immutable scanned images, preferably pinned by digest.
- Requests/limits and liveness/readiness/startup probes set.
- ConfigMap/Secret usage instead of hardcoded config.
- Graceful shutdown (preStop hook + SIGTERM handler) and health endpoints.
- Container lifecycle hooks (postStart/preStop) for init and drain logic.
- PodDisruptionBudget for services that must maintain availability during drains.
- Autoscaling policy based on meaningful metrics (HPA + optionally VPA).
- Rollout and rollback procedure documented.
- topologySpreadConstraints for even distribution across zones/nodes.

---

## 12) Mental Model Summary

Kubernetes is declarative APIs + continuous reconciliation loops:
- Developers declare desired application state.
- Admins declare platform guardrails and shared services.
- Controllers and scheduler converge actual state toward desired state.
- Networking, storage, security, and observability are separate subsystems linked through the API.
- Feedback loops (alerts, telemetry, runbooks) drive ongoing correction and reliability.
