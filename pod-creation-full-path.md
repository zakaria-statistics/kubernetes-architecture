# Pod Creation Full Path: YAML to Running Process to Serving Traffic

This scenario traces the full Kubernetes path from config submission to a live process handling requests.
It emphasizes the exact control flow and data flow through:
- auth/authz
- validation and mutation
- API server + etcd
- controllers + scheduler
- kubelet + CRI + CNI
- Service routing via EndpointSlice + kube-proxy

All diagrams are ASCII.

---

## 1) End-to-End Map (Single View)

```text
Developer/CI
   |
   | kubectl apply -f app.yaml  (or GitOps applies)
   v
+----------------------+
| kube-apiserver       |
| authn -> authz       |
| mutating admission   |
| validating admission |
+----------+-----------+
           |
           | persist desired state
           v
      +----+----+
      |  etcd   |
      +----+----+
           ^
           | watch
  +--------+-------------------------------+
  |                                        |
  |                         +--------------+-----------------+
  |                         | kube-controller-manager         |
  |                         | Deployment -> RS -> Pod         |
  |                         | Service -> EndpointSlice        |
  |                         +--------------+-----------------+
  |                                        |
  | unscheduled Pod                        | ready Pod status
  v                                        v
+------------------+                 +----------------------+
| kube-scheduler   |                 | kube-proxy           |
| chooses node     |                 | service routing rules|
| writes binding   |                 | iptables/ipvs/eBPF   |
+--------+---------+                 +----------+-----------+
         |                                       ^
         | bound Pod                             | watches Service+EndpointSlice
         v                                       |
+--------+---------------------------------------+------------------------------+
| Node (chosen)                                                                 |
|  +----------------------+        +----------------------------------------+   |
|  | kubelet              | -----> | CRI runtime (containerd/CRI-O)        |   |
|  | syncPod loop         |        | create sandbox + containers            |   |
|  +----------+-----------+        +------------------+---------------------+   |
|             |                                         | OCI                |   |
|             | CNI ADD                                 v                    |   |
|             v                                   +-----+-----+              |   |
|       +-----+-----+                             | runc/crun |              |   |
|       | CNI plugin|                             +-----+-----+              |   |
|       +-----+-----+                                   |                    |   |
|             |                                          v                    |   |
|             +--> Pod IP + routes + veth        PID 1 process running       |   |
+------------------------------------------------------------------------------+
                                                |
                                                | readiness passes
                                                v
                                         Service endpoint becomes active
                                                |
                                                v
                                      traffic reaches the Pod process
```

---

## 2) Inputs: Config Artifacts and Dependencies

Typical config set:
- `Deployment` or `Pod` spec (container image, command, ports, probes, resources).
- `Service` (stable virtual IP and load balancing to selected pods).
- `ConfigMap` and `Secret` (runtime config and credentials).
- `ServiceAccount` with RBAC bindings (identity and API permissions).
- Optional `Ingress` or `Gateway` route (external entry).

Hard prerequisites:
- At least one Ready node with enough CPU/memory.
- Working CRI runtime on node (`containerd` or `CRI-O`).
- Working CNI plugin and CNI config.
- API server connected to healthy etcd.
- Image registry reachable from node.

---

## 3) Request Path: From YAML to Stored Desired State

Example command:

```bash
kubectl apply -f app.yaml
```

### 3.1 API Server Request Pipeline

```text
HTTP request arrives at kube-apiserver
  |
  +-> Authentication (who is calling?)
  |    - client cert, token, OIDC, webhook, etc.
  |
  +-> Authorization (is caller allowed?)
  |    - RBAC/ABAC/Webhook authorizer
  |
  +-> API Priority and Fairness (APF)
  |    - queues requests by flow schema + priority level
  |    - protects API server from overload by throttling low-priority callers
  |
  +-> Admission chain
  |    - Mutating admission webhooks: may modify object
  |      examples: inject sidecar (Istio/Linkerd), add labels, defaults,
  |        security context tweaks, inject projected volume mounts
  |    - Schema/defaulting: fill unset fields with API defaults
  |    - ValidatingAdmissionPolicy (CEL-based, native since 1.28 GA)
  |      examples: require labels, restrict image registries — no webhook needed
  |    - Validating admission webhooks: allow or reject final object
  |      examples: OPA/Gatekeeper deny privileged pods, Kyverno require limits
  |
  +-> Object validation and storage conversion
  |
  +-> Persist object in etcd with a new resourceVersion
  |    (resourceVersion = etcd mod_revision; used for optimistic concurrency.
  |     Controllers use it to detect conflicts — if another write happened
  |     since their last read, the update fails with 409 Conflict and retries.)
  |
  +-> Return response to client (includes resourceVersion)
```

Common failure points:
- APF throttled -> `429 Too Many Requests` (queue full or rate limit hit).
- Authn fails -> `401 Unauthorized`.
- Authz fails -> `403 Forbidden`.
- Validation/admission fails -> `422 Unprocessable Entity`.
- Conflict -> `409 Conflict` (resourceVersion mismatch on update).

---

## 4) Object Creation Chain (What Creates What)

Two common paths:

### 4.1 Production Path (Deployment)

```text
Developer applies Deployment
  -> stored in etcd
  -> Deployment controller (watching via SharedInformer cache) notices new Deployment
     (controllers never watch etcd directly — they watch the API server
      via HTTP long-poll/watch, cache objects locally in an informer store,
      and process events from a work queue. This adds small latency but
      protects etcd and allows efficient list/watch fan-out.)
  -> Deployment controller creates ReplicaSet (with ownerReference -> Deployment)
  -> ReplicaSet controller creates Pod object(s) (with ownerReference -> ReplicaSet)
  -> Scheduler binds each Pod to a Node
  -> Kubelet on that Node materializes Pod
```

### 4.2 Direct Pod Path (Less Common for Prod)

```text
Developer applies Pod
  -> stored in etcd
  -> Scheduler binds Pod to a Node
  -> Kubelet on that Node materializes Pod
```

---

## 5) Scheduler Stage: Pending Pod to Node Binding

Scheduler loop for each unscheduled Pod:
1. Watch API for Pods with empty `spec.nodeName` (via informer).
2. Sort queue by PriorityClass (higher priority pods scheduled first).
3. Run scheduling framework plugin pipeline:
   - **PreFilter**: lightweight checks, reject early if impossible.
   - **Filter**: eliminate nodes that cannot run the pod:
     - resource requests fit available capacity
     - node selectors, affinity/anti-affinity
     - taints/tolerations
     - topologySpreadConstraints
     - device plugin availability (GPU, FPGA, etc.)
   - **Score**: rank feasible nodes (resource balance, affinity preference, zone spread).
   - **Reserve**: tentatively claim resources on chosen node.
   - **Permit**: optional hold (e.g. gang scheduling waits for peer pods).
   - **Bind**: write `spec.nodeName` back through API server.
4. If no node fits and pod has higher PriorityClass:
   - **Preemption**: scheduler may evict lower-priority pods to make room.
   - Evicted pods get a graceful termination period before removal.

ASCII:

```text
Pending Pod (no nodeName)
   |
   v
kube-scheduler (scheduling queue ordered by PriorityClass)
   |
   +-> PreFilter
   +-> Filter nodes
   +-> Score nodes
   +-> Reserve on node-X
   +-> Permit (if needed)
   +-> Bind
   |
   v
API write: Pod.spec.nodeName = node-X
   (if no node feasible and preemption enabled:
    evict lower-priority pods, then retry scheduling)
```

---

## 6) Kubelet Stage: Pod Materialization on the Node

Once Pod is bound to a node, kubelet on that node takes over.

Kubelet `syncPod` actions (triggered by PLEG — Pod Lifecycle Event Generator):

  PLEG periodically relists container states from the runtime and generates
  events (ContainerStarted, ContainerDied, etc.) that trigger syncPod.
  When PLEG is unhealthy (slow relist), the node goes NotReady — a common
  production debugging scenario.

1. Read desired pod spec from API.
2. Compute pod spec hash, compare to running state.
3. Ensure volumes exist/mounted:
   - Secrets, ConfigMaps
   - Projected volumes (bound service account tokens — time-limited,
     audience-bound since 1.22+; old long-lived Secret-based tokens deprecated)
   - PVC volumes (CSI node plugin attach/mount)
4. If pod specifies `runtimeClassName`, resolve RuntimeClass to select the
   OCI runtime handler (e.g. runc for standard, runsc for gVisor, kata for Kata).
5. Allocate device plugin resources if requested (GPU, FPGA, SR-IOV via
   kubelet device plugin framework — devices reserved before container start).
6. Ask runtime via CRI to create pod sandbox.
7. Trigger CNI `ADD` for sandbox network.
8. Ask CRI to create/start each init container (sequentially, must succeed).
9. Ask CRI to create/start each regular container.
10. Execute `postStart` lifecycle hook (if defined) — runs immediately after
    container start, in parallel with the entrypoint. If it fails, container
    is killed and restarted per restartPolicy.
11. Run startup probe (if defined), then liveness + readiness probes.
12. Update pod status back to API.

```text
Bound Pod appears in kubelet watch (via PLEG event)
  |
  v
kubelet syncPod
  |
  +-> prepare volumes (secret/configmap/projected-token/pvc)
  +-> resolve RuntimeClass (if specified) -> select OCI handler
  +-> allocate device plugin resources (GPU etc., if requested)
  +-> CRI RunPodSandbox (creates pause container: registry.k8s.io/pause
  |     — this "pause" container holds the network namespace alive
  |       even if app containers crash and restart)
  +-> CNI ADD (network namespace, IP, routes)
  +-> CRI CreateContainer / StartContainer (init containers first, then app)
  +-> execute postStart hook (if defined)
  +-> startup probe -> readiness probe -> liveness probe
  +-> update pod status to API
```

---

## 7) Runtime Internals: CRI to Process

### 7.1 CRI Interactions

Kubelet does not start Linux processes directly.
It calls CRI gRPC endpoints on container runtime.

Typical flow:
1. `RunPodSandbox` (infra container, network namespace anchor).
2. `PullImage`.
3. `CreateContainer`.
4. `StartContainer`.
5. `ContainerStatus`.

### 7.2 Process Launch Path

```text
kubelet
  -> CRI (containerd/CRI-O)
      -> OCI runtime selected by RuntimeClass (default: runc)
         alternatives: crun (faster, Rust-based)
                       runsc (gVisor — user-space kernel sandbox)
                       kata-runtime (Kata Containers — lightweight VM)
          -> Linux namespaces (pid, net, mnt, uts, ipc, user, cgroup)
          -> cgroups v2 resource limits (cpu, memory, IO, pids)
          -> seccomp profile applied
          -> AppArmor/SELinux labels applied
              -> container PID 1 process
```

At this point, the app process exists but may not receive production traffic yet.
Traffic waits until readiness conditions are met.

---

## 8) CNI Stage: Network Wiring

During sandbox setup, runtime invokes CNI plugin chain:
- create veth pair (or use alternative like VXLAN, IPIP, WireGuard, eBPF)
- attach one end to pod netns
- assign Pod IP (may be IPv4, IPv6, or dual-stack — both)
- add routes (pod CIDR routing to node, default gateway)
- configure policy plumbing (implementation-specific: iptables, eBPF, nftables)
- chain multiple CNI plugins if configured (e.g. main + bandwidth + portmap)

Output:
- Pod can send/receive cluster traffic.
- Pod IP is known and later published through EndpointSlice when ready.
- In dual-stack clusters, pod gets both IPv4 and IPv6 addresses.

```text
CRI RunPodSandbox
   |
   v
CNI ADD (plugin chain execution)
   |- create netns wiring (veth, VXLAN, eBPF, etc.)
   |- assign Pod IP (v4/v6/dual-stack)
   |- setup routes
   |- apply bandwidth limits (if bandwidth plugin chained)
   |- apply network policy dataplane hooks
   v
Pod network online
```

---

## 9) Service Activation Path: Readiness, EndpointSlice, kube-proxy

A container being running is not enough for service traffic.

Activation sequence:
1. Kubelet reports container running.
2. Startup probe succeeds (if defined — gates liveness/readiness).
3. Readiness probe succeeds.
4. If `readinessGates` are defined (custom conditions), those must also be True.
   (Used by service meshes, cloud LB controllers, custom operators to gate
    endpoint activation on external conditions beyond the probe.)
5. EndpointSlice controller adds Pod IP:port to EndpointSlice for matching Service.
   - Topology-aware hints may annotate endpoints with zone preference
     to keep traffic zone-local (reduces latency and cross-zone cost).
6. kube-proxy watches Service + EndpointSlice changes.
7. kube-proxy programs node routing rules (iptables/IPVS/eBPF depending stack).
8. Service VIP traffic can now reach that Pod.

```text
Container running
   |
   +-> startup probe OK (if defined)
   +-> readiness probe OK
   +-> readinessGates conditions met (if defined)
   |
   v
EndpointSlice updated with Pod endpoint
   (with topology hints for zone-aware routing if enabled)
   |
   v
kube-proxy updates service routing rules
   |
   v
Service traffic forwarded to Pod IP:targetPort
```

Important:
- kube-proxy is not what starts Pods.
- kube-proxy is what enables Service-level traffic steering.
- In service mesh setups, the sidecar proxy (injected at admission time)
  intercepts traffic before/after it reaches the app container, adding
  mTLS, retries, and observability transparently.

---

## 10) Full Timeline Sequence (YAML to Serving Request)

```text
 1) User/CI: kubectl apply -f app.yaml
 2) API server: APF queuing -> authn -> authz
 3) API server: mutating admission (sidecar injection, defaults)
 4) API server: schema defaulting -> ValidatingAdmissionPolicy (CEL) -> validating webhooks
 5) API server: persist desired objects to etcd (stamped with resourceVersion)
 6) Deployment controller (via informer watch): create ReplicaSet
 7) ReplicaSet controller (via informer watch): create Pod(s)
 8) Scheduler: queue by PriorityClass -> filter -> score -> bind Pod to Node N
    (preempt lower-priority pods if needed)
 9) Kubelet on Node N: PLEG detects new pod, syncPod begins
10) Kubelet: prepare volumes (secrets, projected SA tokens, PVC/CSI mounts)
11) Kubelet: resolve RuntimeClass -> select OCI runtime handler
12) Kubelet: allocate device plugin resources (GPU etc. if requested)
13) Kubelet/CRI: create pod sandbox (pause container holds netns)
14) CNI: attach pod network, assign IP (v4/v6/dual-stack), routes
15) CRI: pull image, create/start init containers (sequentially)
16) CRI: create/start app containers
17) Kubelet: execute postStart hooks (if defined)
18) App process (PID 1) starts in container
19) Kubelet: startup probe passes -> readiness probe passes
20) Kubelet: readinessGates met (if defined)
21) EndpointSlice controller: add pod endpoint (with topology hints)
22) kube-proxy: program routing rules (iptables/IPVS/eBPF)
23) Client request via Service/Ingress reaches Pod process
    (through sidecar proxy if service mesh is present)
```

---

## 11) Request Serving Path After Pod is Ready

### 11.1 In-Cluster Client to Service

```text
Client Pod
  -> DNS lookup: my-api.default.svc.cluster.local
  -> Service ClusterIP
  -> kube-proxy/eBPF dataplane
  -> one ready backend Pod endpoint
  -> container process handles request
```

### 11.2 External Client via Ingress

```text
External client
  -> cloud/edge load balancer
  -> ingress controller pod (or Gateway API implementation)
  -> Service
  -> kube-proxy/eBPF dataplane
  -> ready backend Pod
  -> (if service mesh: sidecar proxy -> app container)
```

### 11.3 Graceful Shutdown Path (Reverse of Activation)

```text
Pod deletion or rolling update initiated
   |
   +-> endpoint removed from EndpointSlice (stop new traffic)
   +-> preStop hook executes (if defined — e.g. sleep 5 for drain)
   +-> SIGTERM sent to PID 1
   +-> app drains in-flight requests during terminationGracePeriodSeconds
   +-> if still running after grace period: SIGKILL
   |
   v
Pod terminated, resources freed

Note: preStop hook and SIGTERM happen in parallel with endpoint removal.
Race condition exists — brief window where traffic arrives after SIGTERM.
preStop sleep (3-10s) mitigates this by giving kube-proxy time to update rules.
```

---

## 12) Minimal YAML Example (Deployment + Service)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-api
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-api
  template:
    metadata:
      labels:
        app: demo-api
    spec:
      serviceAccountName: demo-api
      containers:
      - name: api
        image: registry.example.com/demo-api:v1.2.3
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
        resources:
          requests:
            cpu: "200m"
            memory: "256Mi"
          limits:
            cpu: "1"
            memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: demo-api
  namespace: demo
spec:
  selector:
    app: demo-api
  ports:
  - port: 80
    targetPort: 8080
```

---

## 13) Component Roles and Dependencies (Quick Matrix)

| Component | Role in this path | Needs | Produces |
|---|---|---|---|
| `kube-apiserver` | entrypoint + APF + policy gate + persistence | auth backends, admission config, etcd, APF config | accepted/rejected API writes, watch stream, resourceVersions |
| `etcd` | source of truth (Raft consensus, odd quorum) | quorum health (3/5 members), storage IO | watchable state for controllers via API server |
| `kube-controller-manager` | turns parent objects into child objects (via informers) | API watch/write, leader Lease | RS/Pod/EndpointSlice and other reconciled objects |
| `kube-scheduler` | assigns unscheduled pod to node | node/pod state, scheduling plugins, PriorityClass | Pod binding (may preempt lower-priority pods) |
| `kubelet` | enforces pod on node | API access, CRI socket, CNI config, volume plugins, device plugins | running containers, pod status |
| PLEG | detects container state changes on node | CRI runtime state | syncPod events for kubelet |
| CRI runtime | container lifecycle | image registry, OCI runtime (runc/runsc/kata) | actual container processes |
| CNI plugin | pod network setup | CNI config and dataplane agents | pod IP (v4/v6/dual-stack), routes, network wiring |
| `kube-proxy` | service traffic steering | Service + EndpointSlice watches | node forwarding rules (iptables/IPVS/eBPF) |
| Device plugins | allocate HW resources (GPU, FPGA) | kubelet registration, hardware | device allocation for containers |
| RuntimeClass | selects OCI runtime handler | node runtime config | runtime isolation level (runc/gVisor/Kata) |
| pause container | holds network namespace alive | CRI sandbox creation | stable netns anchor for pod |

---

## 14) Failure Branches Along the Path

```text
APF throttle:
  429 Too Many Requests — API server protecting itself from overload

Auth/Authz fail:
  request denied before persistence (401/403)

Admission validation fail:
  object rejected before etcd write (422)

resourceVersion conflict:
  controller update rejected (409 Conflict) — retries with fresh version

Scheduling fail:
  Pod stays Pending (insufficient resources or constraints mismatch)
  If preemption enabled: lower-priority pods evicted, retry after grace period

Device plugin fail:
  Pod stays Pending — requested device (GPU) not available on any node

Image pull fail:
  Pod enters ImagePullBackOff (registry unreachable, auth fail, image not found)

RuntimeClass fail:
  Pod fails if specified runtime handler not configured on target node

CNI fail:
  Pod stuck ContainerCreating / network setup errors
  (misconfigured CNI, IP exhaustion, IPAM backend down)

postStart hook fail:
  container killed and restarted per restartPolicy

Startup probe fail:
  container killed before liveness/readiness probes ever run
  (protects slow-starting containers from premature liveness kills)

Readiness fail:
  container runs but endpoint not added; no Service traffic

readinessGate fail:
  custom condition not met; endpoint not added even if readiness probe passes

PLEG unhealthy:
  kubelet cannot detect container state changes — node goes NotReady
  (common cause: too many pods on node, slow CRI responses)

kube-proxy or EndpointSlice issue:
  ready Pod exists but Service routing broken
  (stale iptables rules, EndpointSlice controller lag)

Service mesh sidecar fail:
  sidecar not ready — app traffic blackholed even if app container is ready
```

---

## 15) Mental Model

Kubernetes pod creation is not a single action. It is a pipeline of controllers and node agents:
1. API acceptance with APF rate-limiting, security, and policy gates.
2. Desired state persistence in etcd (stamped with resourceVersion for concurrency).
3. Control loop expansion into concrete pod objects (via informer-cached watches).
4. Priority-aware node binding by scheduler (with preemption if needed).
5. Node realization by kubelet (PLEG-driven) + RuntimeClass + device plugins + CRI + CNI.
6. Lifecycle hooks (postStart) and probe progression (startup -> readiness).
7. Service activation by readiness + readinessGates + EndpointSlice + kube-proxy.
8. Optional service mesh sidecar intercept for mTLS and L7 policy.

Only after step 7 (or 8 with a mesh) is the process reliably serving requests
through Kubernetes networking abstractions. Every step has distinct failure modes,
and understanding where a pod is stuck in this pipeline is the core debugging skill.

