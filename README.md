<!-- GitAds-Verify: SRBOZ3AMXPG3MOZXDRKU3ZVGD94JYOS4 -->

# Kubernetes Interview Questions

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/kubernetes-interview-questions@github)](https://gitads.dev/v1/ad-track?source=atryx/kubernetes-interview-questions@github)

> 100+ Kubernetes interview questions with detailed answers — from Pod basics to production cluster architecture. Junior through Principal level.

**The questions interviewers actually ask, not textbook definitions.**

---

## Table of Contents

- [Core Concepts](#core-concepts)
- [Pods & Workloads](#pods--workloads)
- [Networking](#networking)
- [Storage](#storage)
- [Configuration & Secrets](#configuration--secrets)
- [Scheduling & Node Management](#scheduling--node-management)
- [Security](#security)
- [Observability & Debugging](#observability--debugging)
- [Cluster Architecture & Administration](#cluster-architecture--administration)
- [Advanced / Principal Level](#advanced--principal-level)
- [Scenario-Based Questions](#scenario-based-questions)
- [Related Repos](#related-repos)
- [Contributing](#contributing)

---

## Core Concepts

### What is Kubernetes and why do we need it?
**Level:** Junior

Kubernetes is a container orchestration platform that automates deployment, scaling, and management of containerized applications. You need it when:
- You have multiple containers across multiple hosts
- You need automatic scaling, self-healing, and rolling updates
- You need service discovery and load balancing
- Manual container management becomes unsustainable (typically 10+ services)

Without K8s, you'd manually manage container placement, networking, restarts, and scaling across servers.

### Explain the difference between a Pod, Deployment, and Service.
**Level:** Junior

- **Pod:** Smallest deployable unit. One or more containers that share network namespace and storage. Ephemeral — when a Pod dies, it's gone.
- **Deployment:** Manages a set of identical Pods. Handles rolling updates, rollbacks, and desired replica count. You almost never create Pods directly.
- **Service:** Stable network endpoint that routes traffic to Pods. Pods have dynamic IPs; Services provide a fixed DNS name and IP.

```yaml
# Deployment creates Pods
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
      - name: api
        image: api:v1.2
---
# Service routes traffic to Pods
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
  - port: 80
    targetPort: 8080
```

### What is the difference between a ReplicaSet and a Deployment?
**Level:** Junior

A **ReplicaSet** ensures a specified number of Pod replicas are running. A **Deployment** is a higher-level abstraction that manages ReplicaSets and provides:
- Rolling updates (create new RS, scale up, scale down old RS)
- Rollback capability (`kubectl rollout undo`)
- Revision history

You should always use Deployments. The only time you'd use a bare ReplicaSet is in edge cases with custom controllers.

### Explain the Kubernetes control plane components.
**Level:** Mid

| Component | Role |
|-----------|------|
| **kube-apiserver** | REST API frontend. All communication goes through it. Validates and processes API requests. |
| **etcd** | Distributed key-value store. Stores all cluster state. The single source of truth. |
| **kube-scheduler** | Watches for unscheduled Pods, selects a node based on resource requirements, affinity rules, and constraints. |
| **kube-controller-manager** | Runs controllers (Deployment, ReplicaSet, Node, Job controllers). Each controller watches desired vs actual state and reconciles. |
| **cloud-controller-manager** | Manages cloud-specific resources (load balancers, storage volumes, node lifecycle). |

On worker nodes:
| Component | Role |
|-----------|------|
| **kubelet** | Agent on each node. Ensures containers in Pods are running. Reports node status. |
| **kube-proxy** | Maintains network rules (iptables/IPVS) for Service routing on each node. |
| **Container runtime** | Actually runs containers (containerd, CRI-O). Docker was deprecated as runtime in K8s 1.24. |

### What happens when you run `kubectl apply -f deployment.yaml`?
**Level:** Mid

1. `kubectl` validates the YAML and sends an HTTP POST/PUT to the **kube-apiserver**
2. **kube-apiserver** authenticates, authorizes (RBAC), and validates the request
3. **kube-apiserver** persists the Deployment object to **etcd**
4. **Deployment controller** (in controller-manager) detects the new Deployment, creates a **ReplicaSet**
5. **ReplicaSet controller** detects the ReplicaSet, creates **Pod** objects
6. **kube-scheduler** detects unscheduled Pods, assigns them to nodes
7. **kubelet** on each assigned node pulls the container image and starts the container
8. **kube-proxy** updates iptables/IPVS rules for Service routing

---

## Pods & Workloads

### What is a sidecar container and when would you use one?
**Level:** Mid

A sidecar is an additional container running alongside the main application container in the same Pod. They share network and storage. Use cases:

- **Log collector:** Fluentd/Filebeat sidecar ships logs to centralized logging
- **Service mesh proxy:** Envoy/Istio sidecar handles mTLS, retries, circuit breaking
- **Config reloader:** Watches ConfigMap changes and signals the main container

As of K8s 1.28+, native sidecar containers (init containers with `restartPolicy: Always`) are supported, solving the startup/shutdown ordering problem.

### Explain the difference between a StatefulSet and a Deployment.
**Level:** Mid

| Feature | Deployment | StatefulSet |
|---------|------------|-------------|
| Pod names | Random suffix (api-**7d4f8b**) | Ordered index (db-**0**, db-**1**, db-**2**) |
| Scaling | All Pods identical, any order | Ordered creation (0→1→2) and deletion (2→1→0) |
| Storage | Shared or no persistent storage | Each Pod gets its own PersistentVolumeClaim |
| Network identity | No stable hostname | Stable DNS: `pod-name.service-name.namespace.svc.cluster.local` |
| Use case | Stateless apps (APIs, web servers) | Stateful apps (databases, Kafka, ZooKeeper) |

**Follow-up:** "When would you NOT use a StatefulSet for a database?" — When using a database operator (like CloudNativePG or Vitess) that manages its own state, or when using a managed database service.

### What are Init Containers and why are they useful?
**Level:** Mid

Init containers run before app containers start and must complete successfully. Use cases:
- Wait for a dependent service to be ready
- Clone a git repo or download config
- Run database migrations
- Set up file permissions

```yaml
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z postgres 5432; do sleep 2; done']
- name: migrate
  image: api:v1.2
  command: ['./migrate', 'up']
```

Init containers run sequentially. If any fails, the Pod restarts (respecting `restartPolicy`).

### Explain DaemonSet, Job, and CronJob.
**Level:** Junior

- **DaemonSet:** Runs exactly one Pod on every node (or a subset). Used for: log collectors, monitoring agents, network plugins.
- **Job:** Runs Pods to completion. For batch/one-off tasks (data migration, report generation). Ensures specified number of completions.
- **CronJob:** Creates Jobs on a schedule (cron syntax). For recurring tasks (nightly backups, hourly reports).

```yaml
# CronJob: backup every night at 2 AM
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-backup
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: backup-tool:v1
          restartPolicy: OnFailure
```

---

## Networking

### Explain the Kubernetes networking model.
**Level:** Mid

Kubernetes networking has three fundamental rules:
1. **Every Pod gets its own IP address** (no NAT between Pods)
2. **All Pods can communicate with all other Pods** without NAT (flat network)
3. **Agents on a node can communicate with all Pods on that node**

This is implemented by CNI plugins (Calico, Cilium, Flannel, Weave). The CNI plugin sets up:
- Pod-to-Pod networking (overlay or native routing)
- Network policies (firewall rules)
- IP address management (IPAM)

### What are the different Service types?
**Level:** Junior

| Type | Description | Use Case |
|------|-------------|----------|
| **ClusterIP** | Internal IP, reachable only within cluster | Service-to-service communication |
| **NodePort** | Exposes on each node's IP at a static port (30000-32767) | Development, testing |
| **LoadBalancer** | Provisions cloud LB, gets external IP | Production external traffic (cloud) |
| **ExternalName** | DNS CNAME to external service | Bridging external services into cluster |
| **Headless** (ClusterIP: None) | No cluster IP, DNS returns Pod IPs directly | StatefulSets, service discovery |

### How does an Ingress work?
**Level:** Mid

An Ingress is an API object that manages external HTTP/HTTPS access to Services. It requires an Ingress controller (NGINX, Traefik, HAProxy, or cloud-native like ALB).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: api-v2
            port:
              number: 80
  tls:
  - hosts:
    - api.example.com
    secretName: api-tls
```

**Gateway API** (K8s 1.27+ GA) is the successor to Ingress, offering richer routing, multi-tenancy, and protocol support.

### What are Network Policies and how do they work?
**Level:** Senior

Network Policies are firewall rules for Pods. By default, all Pods can communicate with all other Pods. Network Policies restrict this.

```yaml
# Allow only frontend Pods to reach backend on port 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - port: 8080
```

**Critical:** Network Policies require a CNI plugin that supports them (Calico, Cilium). Flannel does NOT support Network Policies. If no policy exists for a Pod, all traffic is allowed (default allow). Once any policy selects a Pod, traffic not explicitly allowed is denied (default deny for that Pod).

---

## Storage

### Explain PersistentVolume, PersistentVolumeClaim, and StorageClass.
**Level:** Mid

- **PersistentVolume (PV):** A piece of storage provisioned by an admin or dynamically. Cluster-level resource (not namespaced).
- **PersistentVolumeClaim (PVC):** A request for storage by a Pod. Namespaced. Binds to a matching PV.
- **StorageClass:** Defines how storage is dynamically provisioned. Specifies provisioner, parameters, and reclaim policy.

```yaml
# StorageClass for AWS EBS
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iopsPerGB: "3000"
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
---
# PVC requests storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi
```

**`volumeBindingMode: WaitForFirstConsumer`** — delays PV provisioning until a Pod using the PVC is scheduled. Ensures the volume is created in the same AZ as the node.

### What are the access modes for PersistentVolumes?
**Level:** Mid

| Mode | Abbreviation | Description |
|------|-------------|-------------|
| ReadWriteOnce | RWO | Mounted read-write by a single node |
| ReadOnlyMany | ROX | Mounted read-only by many nodes |
| ReadWriteMany | RWX | Mounted read-write by many nodes |
| ReadWriteOncePod | RWOP | Mounted read-write by a single Pod (K8s 1.27+) |

**Important:** RWO means single **node**, not single Pod. Multiple Pods on the same node can share an RWO volume. For true single-Pod access, use RWOP.

---

## Configuration & Secrets

### What is the difference between ConfigMaps and Secrets?
**Level:** Junior

Both store configuration data as key-value pairs. The differences:

| Feature | ConfigMap | Secret |
|---------|-----------|--------|
| Data type | Plain text | Base64-encoded (NOT encrypted by default) |
| Size limit | 1 MB | 1 MB |
| Use case | Config files, environment variables | Passwords, tokens, TLS certificates |
| Mounted as | Env vars or volume files | Env vars or volume files |
| Encryption at rest | No | Optional (EncryptionConfiguration) |

**Critical:** Secrets are NOT secure by default. They're base64-encoded (not encrypted) and stored in etcd in plaintext unless you enable encryption at rest. For production:
- Enable etcd encryption at rest
- Use external secret managers (Vault, AWS Secrets Manager) with operators like External Secrets Operator
- Use RBAC to restrict Secret access

### How do you reload configuration without restarting Pods?
**Level:** Senior

Three approaches:
1. **Volume-mounted ConfigMaps** auto-update when the ConfigMap changes (kubelet syncs every 60s). App must watch for file changes.
2. **Reloader** (stakater/reloader) — watches ConfigMaps/Secrets and triggers rolling restart on changes.
3. **Config hash annotation** — include ConfigMap hash in Pod template annotations. When ConfigMap changes, hash changes → triggers rolling update.

```yaml
# Approach 3: config hash
spec:
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

---

## Scheduling & Node Management

### How does the Kubernetes scheduler decide where to place a Pod?
**Level:** Senior

The scheduler uses a two-phase process:

**Phase 1 — Filtering:** Eliminate nodes that can't run the Pod
- Insufficient CPU/memory (resource requests)
- Node selectors don't match
- Taints not tolerated
- PV topology constraints
- Pod affinity/anti-affinity rules

**Phase 2 — Scoring:** Rank remaining nodes
- Least requested resources (spread load)
- Node affinity preferences (soft rules)
- Pod topology spread constraints
- Image locality (node already has the container image)

### Explain Taints, Tolerations, and Node Affinity.
**Level:** Mid

**Taints** (on nodes) repel Pods. **Tolerations** (on Pods) allow Pods to be scheduled on tainted nodes.

```bash
# Taint a node
kubectl taint nodes gpu-node gpu=true:NoSchedule

# Only Pods with this toleration can be scheduled on gpu-node
```
```yaml
tolerations:
- key: "gpu"
  operator: "Equal"
  value: "true"
  effect: "NoSchedule"
```

Taint effects:
- **NoSchedule:** New Pods won't be scheduled (existing stay)
- **PreferNoSchedule:** Scheduler tries to avoid, but will use if necessary
- **NoExecute:** Evicts existing Pods that don't tolerate

**Node Affinity** is like a node selector but more expressive:
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:  # hard rule
      nodeSelectorTerms:
      - matchExpressions:
        - key: topology.kubernetes.io/zone
          operator: In
          values: [us-east-1a, us-east-1b]
    preferredDuringSchedulingIgnoredDuringExecution:  # soft rule
      - weight: 80
        preference:
          matchExpressions:
          - key: node-type
            operator: In
            values: [compute-optimized]
```

### What are Pod Disruption Budgets (PDBs)?
**Level:** Senior

PDBs limit voluntary disruptions (node drain, cluster upgrades). They ensure minimum availability during maintenance.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2    # OR maxUnavailable: 1
  selector:
    matchLabels:
      app: api
```

If `minAvailable: 2` and you have 3 replicas, `kubectl drain` will only evict 1 Pod at a time, waiting for the replacement to be ready before evicting the next.

---

## Security

### Explain RBAC in Kubernetes.
**Level:** Mid

RBAC (Role-Based Access Control) controls who can do what in the cluster.

| Resource | Scope | Description |
|----------|-------|-------------|
| **Role** | Namespace | Set of permissions within a namespace |
| **ClusterRole** | Cluster-wide | Set of permissions across all namespaces |
| **RoleBinding** | Namespace | Grants a Role to a user/group/service account |
| **ClusterRoleBinding** | Cluster-wide | Grants a ClusterRole cluster-wide |

```yaml
# Role: allow reading Pods in the "app" namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: app
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
# Bind to a service account
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: app
subjects:
- kind: ServiceAccount
  name: monitoring
  namespace: app
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### What are Pod Security Standards (PSS)?
**Level:** Senior

PSS replaced the deprecated PodSecurityPolicy (PSP) in K8s 1.25. Three levels:

| Level | Description |
|-------|-------------|
| **Privileged** | No restrictions (for system workloads) |
| **Baseline** | Prevents known privilege escalations (no hostNetwork, no privileged containers) |
| **Restricted** | Hardened (must run as non-root, drop all capabilities, read-only root filesystem) |

Applied via namespace labels:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### How do you secure container images in Kubernetes?
**Level:** Senior

1. **Image scanning:** Trivy, Grype, or Snyk in CI/CD pipeline
2. **Signed images:** Cosign/Sigstore — verify image provenance
3. **Admission controllers:** Kyverno or OPA Gatekeeper to enforce policies:
   - Only allow images from approved registries
   - Require image digest (not just tag)
   - Block `latest` tag
4. **Minimal base images:** Distroless, Alpine, or scratch
5. **Read-only filesystem:** `securityContext.readOnlyRootFilesystem: true`

---

## Observability & Debugging

### How do you debug a Pod that's in CrashLoopBackOff?
**Level:** Mid

Step-by-step debugging process:

```bash
# 1. Check Pod status and events
kubectl describe pod <name>

# 2. Check current and previous logs
kubectl logs <name>
kubectl logs <name> --previous

# 3. Check if it's an OOMKill
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[0].lastState}'

# 4. If the container crashes too fast to log, override the entrypoint
kubectl run debug --image=<same-image> --command -- sleep 3600
kubectl exec -it debug -- sh

# 5. Check resource limits — is the container being OOM killed?
kubectl top pod <name>

# 6. Check liveness probe — is it killing a healthy but slow container?
kubectl get pod <name> -o yaml | grep -A10 livenessProbe
```

Common causes: wrong command/entrypoint, missing config/secrets, dependency not ready, OOM kill, failing liveness probe.

### Explain liveness, readiness, and startup probes.
**Level:** Mid

| Probe | Purpose | Failure Action |
|-------|---------|----------------|
| **Liveness** | Is the container alive? | Kill and restart the container |
| **Readiness** | Can the container handle traffic? | Remove from Service endpoints (no traffic) |
| **Startup** | Has the container started? | Block liveness/readiness until success |

```yaml
containers:
- name: api
  livenessProbe:
    httpGet:
      path: /healthz
      port: 8080
    initialDelaySeconds: 15
    periodSeconds: 10
    failureThreshold: 3
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
    periodSeconds: 5
    failureThreshold: 3
  startupProbe:
    httpGet:
      path: /healthz
      port: 8080
    failureThreshold: 30
    periodSeconds: 10
    # Gives the app up to 300s (30 × 10s) to start
```

**Common mistake:** Setting liveness probe too aggressively on slow-starting apps. Use startup probes for apps that take time to initialize.

---

## Cluster Architecture & Administration

### How do you perform a zero-downtime rolling update?
**Level:** Senior

Requirements for true zero-downtime:
1. **Multiple replicas** (at least 2)
2. **Rolling update strategy** with proper `maxUnavailable` and `maxSurge`
3. **Readiness probes** that accurately reflect when the app can handle traffic
4. **Graceful shutdown** handling SIGTERM (drain connections before exiting)
5. **Pod Disruption Budget** to protect minimum availability
6. **PreStop hook** to delay shutdown until load balancer updates

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0     # Never have fewer than desired
      maxSurge: 1           # Create 1 extra Pod during update
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
      - name: api
        lifecycle:
          preStop:
            exec:
              command: ["sh", "-c", "sleep 10"]  # Wait for LB to deregister
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
```

### How does Horizontal Pod Autoscaler (HPA) work?
**Level:** Mid

HPA automatically scales the number of Pods based on observed metrics:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
```

**How it calculates:** `desiredReplicas = ceil(currentReplicas × (currentMetricValue / desiredMetricValue))`

**Common pitfall:** HPA requires resource requests to be set. Without requests, CPU utilization can't be calculated.

---

## Advanced / Principal Level

### How would you design a multi-tenant Kubernetes platform?
**Level:** Principal

Multi-tenancy approaches (from weakest to strongest isolation):

1. **Namespace per tenant** — RBAC + ResourceQuotas + NetworkPolicies + LimitRanges
2. **Virtual clusters** (vCluster) — each tenant gets a virtual control plane
3. **Cluster per tenant** — strongest isolation, highest cost

For namespace-per-tenant (most common):
```yaml
# ResourceQuota per tenant
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-a-quota
  namespace: tenant-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"
    services: "10"
    persistentvolumeclaims: "10"
```

Plus: Hierarchical Namespace Controller for nested namespaces, Kyverno/OPA for policy enforcement, Capsule or similar multi-tenancy operators.

### Explain the Operator pattern.
**Level:** Senior

An Operator extends Kubernetes with custom controllers that manage application-specific lifecycle. Components:

- **Custom Resource Definition (CRD):** Defines a new resource type (e.g., `PostgresCluster`)
- **Custom Controller:** Watches CRD instances, reconciles desired vs actual state

```yaml
# CRD instance (desired state)
apiVersion: postgres.example.com/v1
kind: PostgresCluster
metadata:
  name: my-db
spec:
  replicas: 3
  version: "16"
  storage: 100Gi
  backup:
    schedule: "0 2 * * *"
    retention: 7d
```

The controller handles: provisioning, scaling, backups, failover, upgrades — encoding operational knowledge as code.

### How would you handle cluster upgrades with zero downtime?
**Level:** Principal

1. **Control plane first:** Upgrade control plane nodes one at a time (managed K8s does this automatically)
2. **Worker nodes:** 
   - Blue/green: provision new node pool with new version → cordon/drain old nodes → delete old pool
   - Rolling: drain one node at a time → upgrade → uncordon
3. **Pre-upgrade checklist:**
   - Check deprecated API versions (`kubectl deprecations`)
   - Verify PDBs are in place for critical workloads
   - Test in staging first
   - Check addon compatibility (CNI, CSI, Ingress controller)
4. **Skip no more than 1 minor version** (1.28 → 1.29 ok, 1.28 → 1.30 not supported)

---

## Scenario-Based Questions

### "Your Pod is stuck in Pending state. How do you troubleshoot?"
**Level:** Mid

```bash
kubectl describe pod <name>
# Check Events section for the reason
```

Common causes:
| Reason | Solution |
|--------|----------|
| Insufficient CPU/memory | Reduce requests, add nodes, or use Cluster Autoscaler |
| No matching node (selector/affinity) | Fix node labels or relax constraints |
| Taint not tolerated | Add toleration or remove taint |
| PVC not bound | Check StorageClass, PV availability, AZ constraints |
| Too many Pods on namespace (ResourceQuota) | Increase quota or clean up |

### "Traffic to your Service is uneven — one Pod gets 80% of requests. Why?"
**Level:** Senior

Possible causes:
1. **Long-lived connections** (gRPC, WebSocket) — kube-proxy uses connection-level balancing, not request-level. Fix: use a service mesh (Istio, Linkerd) for L7 load balancing.
2. **Client-side caching** of DNS → always hitting same Pod. Fix: lower DNS TTL.
3. **Unequal Pod readiness** — some Pods ready faster, accumulate connections. Fix: readiness gates.
4. **ExternalTrafficPolicy: Local** — traffic only goes to Pods on the receiving node.

### "Your cluster costs doubled last month. How do you investigate and reduce?"
**Level:** Senior

Investigation:
```bash
# Find over-provisioned workloads
kubectl top pods --all-namespaces --sort-by=cpu
# Compare requests vs actual usage
kubectl get pods -o custom-columns="NAME:.metadata.name,REQ_CPU:.spec.containers[0].resources.requests.cpu,REQ_MEM:.spec.containers[0].resources.requests.memory"
```

Reduction strategies:
1. **Right-size requests** — use VPA (Vertical Pod Autoscaler) recommendations
2. **Enable Cluster Autoscaler** — scale down unused nodes
3. **Spot/preemptible instances** for non-critical workloads
4. **Karpenter** (AWS) for better bin-packing and instance selection
5. **Delete orphaned PVs, LoadBalancers, and unused namespaces**
6. **ResourceQuotas** to prevent runaway resource claims

---

## Related Repos

| Repo | Description |
|------|-------------|
| [devops-interview-questions](https://github.com/atryx/devops-interview-questions) | 100+ DevOps interview questions with answers |
| [system-design-interview-prep](https://github.com/atryx/system-design-interview-prep) | System design frameworks and real questions |
| [ai-engineer-interview-questions](https://github.com/atryx/ai-engineer-interview-questions) | AI/ML engineer interview questions |
| [cloud-architect-interview-questions](https://github.com/atryx/cloud-architect-interview-questions) | Cloud architect interview prep |
| [what-they-dont-tell-you-about-kubernetes](https://github.com/atryx/what-they-dont-tell-you-about-kubernetes) | K8s gotchas from production |
| [docker-cheatsheet](https://github.com/atryx/docker-cheatsheet) | Docker commands cheat sheet |

---

## Contributing

Have a K8s question that tripped you up in an interview? PRs welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

[MIT](LICENSE)

---

**If this helped you prepare, give it a ⭐ — it helps others find it too.**

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/kubernetes-interview-questions@github)](https://gitads.dev/v1/ad-track?source=atryx/kubernetes-interview-questions@github)
