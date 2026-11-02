# Kubernetes Handbook: Beginner to Production

## Table of Contents

**Part I: Foundations (Beginner)**

1. [Why Kubernetes Exists](#1-why-kubernetes-exists)
2. [Architecture: Control Plane and Nodes](#2-architecture-control-plane-and-nodes)
3. [Local Clusters and kubectl](#3-local-clusters-and-kubectl)
4. [The Declarative Model and Reconciliation](#4-the-declarative-model-and-reconciliation)
5. [Pods](#5-pods)
6. [Labels, Selectors, Annotations and Namespaces](#6-labels-selectors-annotations-and-namespaces)
7. [Deployments and ReplicaSets](#7-deployments-and-replicasets)
8. [Services and Cluster DNS](#8-services-and-cluster-dns)
9. [ConfigMaps and Secrets](#9-configmaps-and-secrets)

**Part II: Running Real Applications (Intermediate)**

10. [Probes: Startup, Readiness, Liveness](#10-probes-startup-readiness-liveness)
11. [Resources: Requests, Limits and QoS](#11-resources-requests-limits-and-qos)
12. [Graceful Shutdown and Zero-Downtime Rollouts](#12-graceful-shutdown-and-zero-downtime-rollouts)
13. [Ingress and Gateway API](#13-ingress-and-gateway-api)
14. [Storage: Volumes, PVs, PVCs and StorageClasses](#14-storage-volumes-pvs-pvcs-and-storageclasses)
15. [Workload Types: StatefulSet, DaemonSet, Job, CronJob](#15-workload-types-statefulset-daemonset-job-cronjob)
16. [Init Containers and Sidecars](#16-init-containers-and-sidecars)
17. [Packaging: Kustomize and Helm](#17-packaging-kustomize-and-helm)
18. [Developer Workflow: Inner Loop on Kubernetes](#18-developer-workflow-inner-loop-on-kubernetes)

**Part III: Production Engineering (Advanced)**

19. [Scheduling: Affinity, Taints and Topology Spread](#19-scheduling-affinity-taints-and-topology-spread)
20. [Autoscaling: HPA, VPA, KEDA and Node Scaling](#20-autoscaling-hpa-vpa-keda-and-node-scaling)
21. [Availability: PDBs, Zones and Disruptions](#21-availability-pdbs-zones-and-disruptions)
22. [Networking Deep Dive: CNI, kube-proxy, NetworkPolicy](#22-networking-deep-dive-cni-kube-proxy-networkpolicy)
23. [Security: RBAC, ServiceAccounts and Pod Security](#23-security-rbac-serviceaccounts-and-pod-security)
24. [Identity and Secrets on Azure](#24-identity-and-secrets-on-azure)
25. [Policy and Admission Control](#25-policy-and-admission-control)
26. [Observability: Logs, Metrics, Traces](#26-observability-logs-metrics-traces)
27. [GitOps and CI/CD](#27-gitops-and-cicd)
28. [Progressive Delivery: Blue-Green and Canary](#28-progressive-delivery-blue-green-and-canary)
29. [Troubleshooting Playbook](#29-troubleshooting-playbook)

**Part IV: AKS and Platform Engineering (Expert)**

30. [AKS Cluster Design](#30-aks-cluster-design)
31. [Upgrades and Day-2 Operations](#31-upgrades-and-day-2-operations)
32. [Extending Kubernetes: CRDs, Controllers, Operators](#32-extending-kubernetes-crds-controllers-operators)
33. [Multi-Tenancy and Platform Engineering](#33-multi-tenancy-and-platform-engineering)
34. [End-to-End: Multi-Region AKS Behind Azure Traffic Manager](#34-end-to-end-multi-region-aks-behind-azure-traffic-manager)
35. [Production Readiness Checklist](#35-production-readiness-checklist)

**Part V: Interview Prep**

36. [Interview Questions and Answers](#36-interview-questions-and-answers)
37. [kubectl Cheat Sheet](#37-kubectl-cheat-sheet)

## How to Read This Handbook

This is the follow-up to the [Docker Handbook](../docker/docker-handbook.md). It is written for an engineer who ships C#/.NET, Node.js and Azure PaaS workloads, can build a production-grade container image, and now wants to go from "I can `kubectl apply` a YAML file I copied" to "I can design, secure and operate workloads on AKS."

- **Part I** builds the mental model: what the cluster is made of, how desired state works, and the five or six objects you use every day. Read section 4 even if you already use Kubernetes; most confusing behaviour comes from not internalising reconciliation.
- **Part II** is about running real applications well: probes, resources, rollouts, ingress, storage, packaging.
- **Part III** is where production problems live: scheduling, autoscaling, disruptions, networking, security, identity, observability, delivery.
- **Part IV** is the AKS and platform view: cluster design, upgrades, operators, multi-tenancy, and an end-to-end multi-region deployment that ties everything together.

Each major topic follows: **Problem → Concept → Code → Gotchas**.

The Docker handbook ended with the [container contract](../docker/docker-handbook.md#28-the-container-contract-for-orchestrators): immutable image, config from env, stateless, logs to stdout, handles SIGTERM, separate liveness/readiness endpoints, non-root, behaves under limits. This handbook assumes your images already honour it. Kubernetes doesn't fix a bad image; it exposes it at scale.

### Running Example

The same system from the Docker handbook, now running in an AKS cluster in a namespace called `shop`:

```
                        ┌───────────────────────────── AKS cluster ─────────────────────────────┐
                        │  namespace: shop                                                       │
  browser ──▶ Gateway ──┼──▶ Service web ──▶ Deployment web (nginx + React SPA)  x2              │
   (Azure LB /          │                                                                       │
    App Gateway for     │──▶ Service order-api ──▶ Deployment order-api (.NET)  x3..10 (HPA)     │
    Containers)         │                              │              │                         │
                        │                              │ events       │ Workload Identity       │
                        │                              ▼              ▼                         │
                        │                     StatefulSet redis   Azure SQL / Key Vault ────────┼──▶ (Azure PaaS)
                        │                              ▲                                        │
                        │                              │ consumes                               │
                        │                  Deployment notifier (Node worker)  x0..20 (KEDA)     │
                        │                                                                       │
                        │  Job: order-db-migrate (runs before each order-api release)           │
                        └───────────────────────────────────────────────────────────────────────┘
```

Images come from `contoso.azurecr.io`, listen on port 8080, run as UID 1654, and expose `/health/live` and `/health/ready`, exactly as built in the Docker handbook.

### Translating From Docker and Azure PaaS

| You know                                        | Kubernetes equivalent                                              |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| `docker run`                                    | Pod (but you create it through a Deployment)                       |
| Compose service with `replicas: 3`              | Deployment with `replicas: 3`                                      |
| Compose service name DNS                        | Service + cluster DNS (`order-api.shop.svc.cluster.local`)         |
| `-p 8080:80`                                    | Service `type: LoadBalancer`, Ingress or Gateway                    |
| `--env-file`                                    | ConfigMap + `envFrom`                                              |
| App Service App Settings                        | ConfigMap / Secret / Key Vault via CSI                             |
| App Service Managed Identity                    | **Workload Identity** (federated ServiceAccount)                   |
| Deployment slots + swap                         | Rolling update, or blue-green with two Deployments / Services      |
| App Service scale-out rules                     | HorizontalPodAutoscaler / KEDA ScaledObject                        |
| App Service plan (VM size)                      | Node pool (VM Scale Set)                                           |
| Health check path                               | readiness / liveness / startup probes                              |
| WebJobs / Functions timer trigger               | CronJob                                                            |
| ARM/Bicep template for the app                  | Manifests, Kustomize overlays, Helm chart                          |
| Kudu console                                    | `kubectl exec`, `kubectl debug`                                    |

The big shift from PaaS: **App Service hides the cluster; AKS hands it to you.** You now own node sizing, upgrades, network design, ingress, certificates, policy and the blast radius of a bad YAML change. In exchange you get a single, uniform API for every workload.

---

# Part I: Foundations (Beginner)

## 1. Why Kubernetes Exists

### The Problem

You have well-built images. Now you need to run 40 of them across 12 VMs. Somebody has to decide which VM runs which container, restart containers that crash, move them when a VM dies, roll out a new version without downtime, route traffic only to healthy instances, scale out at 9 a.m. and back in at night, and give every service a stable name even though its containers come and go.

Doing that with scripts and `docker run` over SSH works for three containers. It turns into an unmaintainable, snowflake platform by the tenth.

### Core Concept

Kubernetes is a **distributed system that continuously drives the actual state of a cluster toward a desired state you declare through an API.**

You don't say "start three containers on VM 4." You say "there should be three replicas of `order-api:1.4.2`, each with 250m CPU and 384Mi of memory, reachable as `order-api`." Kubernetes picks nodes, starts containers, watches them, and fixes any drift forever.

```
   you ──▶ desired state (YAML) ──▶ API server ──▶ etcd
                                         │
                       controllers watch │ and act
                                         ▼
                              actual state on nodes
                                         │
                         observed status └──▶ written back to the API
```

What you get:

| Capability                     | Without Kubernetes                      | With Kubernetes                                    |
| ------------------------------ | --------------------------------------- | -------------------------------------------------- |
| Placement                      | You pick a VM                           | Scheduler bin-packs based on requests and rules    |
| Self-healing                   | Monitoring + a human + SSH              | Controllers recreate failed pods, replace nodes    |
| Rollouts                       | Custom scripts                          | Declarative rolling updates with rollback          |
| Service discovery              | Config files with IPs                   | DNS names backed by live endpoint lists            |
| Scaling                        | Manual / VMSS rules                     | HPA, KEDA, cluster autoscaler                      |
| Config and secrets             | Per-VM files                            | API objects mounted or injected                    |
| Uniform API                    | Different tools per concern             | One API, one RBAC model, one audit log             |

### What Kubernetes Is Not

- **Not a PaaS.** No built-in build system, no app framework, no managed database. It's a platform for building platforms.
- **Not free of operational cost.** Clusters need upgrades, capacity planning, security patching and someone who understands them.
- **Not always the right choice.** For a handful of HTTP services, Azure Container Apps (Kubernetes underneath, no cluster to run) or App Service is usually cheaper in people-time. See [section 30](#30-aks-cluster-design) for when AKS earns its keep.

---

## 2. Architecture: Control Plane and Nodes

### The Component Map

```
 ┌──────────────────────────── Control plane (managed by Azure on AKS) ────────────────────────────┐
 │                                                                                                  │
 │   kube-apiserver  ◀──────▶  etcd (the only stateful component: all cluster state)               │
 │      ▲    ▲    ▲                                                                                 │
 │      │    │    └── kube-scheduler          (assigns unscheduled pods to nodes)                  │
 │      │    └─────── kube-controller-manager (Deployment, ReplicaSet, Node, Job... controllers)   │
 │      │             cloud-controller-manager (Azure LBs, routes, node lifecycle)                 │
 └──────┼───────────────────────────────────────────────────────────────────────────────────────────┘
        │ HTTPS (watch / list / patch)
 ┌──────┼──────────── Worker node (an Azure VM in a VM Scale Set) ─────────────┐
 │      ▼                                                                       │
 │   kubelet ──CRI──▶ containerd ──▶ runc ──▶ your containers                   │
 │   kube-proxy (or Cilium eBPF): programs Service routing on the node           │
 │   CNI plugin: gives each pod an IP and connects it to the network            │
 │   CSI node plugins: attach/mount Azure Disk, Azure Files, Key Vault          │
 └──────────────────────────────────────────────────────────────────────────────┘
```

| Component                    | Role                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| **kube-apiserver**           | The front door. Authenticates, authorises, runs admission, validates, persists to etcd. Everything, including other components, talks only to it. |
| **etcd**                     | Consistent key-value store (Raft). If etcd is lost without backup, the cluster is lost.  |
| **kube-scheduler**           | Watches for pods with no `nodeName`, filters nodes that fit, scores them, binds the pod. |
| **kube-controller-manager**  | Dozens of control loops (Deployment, ReplicaSet, Job, EndpointSlice, Node lifecycle...). |
| **cloud-controller-manager** | Talks to Azure: creates load balancers for Services, manages routes, removes deleted VMs. |
| **kubelet**                  | Node agent. Watches pods bound to its node, asks the runtime to start them, runs probes, reports status. |
| **kube-proxy**               | Programs iptables/IPVS (or is replaced by eBPF in Cilium) so Service virtual IPs work.  |
| **Container runtime**        | containerd via CRI. Same OCI images you built with Docker.                               |

### Life of a `kubectl apply`

```
 1. kubectl apply -f deploy.yaml
 2. API server: authN (Entra ID token) → authZ (RBAC) → mutating admission → schema validation
               → validating admission (Pod Security, Azure Policy) → write Deployment to etcd
 3. Deployment controller sees new Deployment       → creates ReplicaSet
 4. ReplicaSet controller sees desired 3, actual 0  → creates 3 Pods (no nodeName)
 5. Scheduler sees 3 unscheduled Pods               → picks nodes, sets spec.nodeName
 6. kubelet on each chosen node sees a Pod for it   → pulls image, creates sandbox (CNI gives IP),
                                                      starts containers, runs probes
 7. kubelet reports Ready                           → EndpointSlice controller adds pod IP to Service
 8. kube-proxy on every node                        → updates rules; traffic now flows
```

No component calls another directly. Each watches the API for objects it cares about and writes its results back. That loose coupling is why Kubernetes is extensible and why you can debug it by reading objects and events.

### Managed Control Plane on AKS

On AKS, Azure runs the API server, etcd, scheduler and controllers. You don't see those VMs. You pay for (and patch, via node image upgrades) only the worker nodes, plus an optional uptime SLA tier for the control plane (Standard tier; use it for production).

- **System node pool**: runs cluster add-ons (CoreDNS, metrics-server, konnectivity agent, CSI drivers). Keep your apps off it.
- **User node pools**: run your workloads. Different pools for different VM sizes, OS (Linux/Windows), GPU or spot.

### Interview Angle

> "The API server is the only component that talks to etcd. Everything else is a controller watching the API and reconciling. The scheduler only decides placement; the kubelet makes it real. If the control plane goes down, running pods keep running, but nothing self-heals, scales or deploys until it's back."

---

## 3. Local Clusters and kubectl

### Pick a Local Cluster

| Tool                          | Notes                                                                       |
| ----------------------------- | --------------------------------------------------------------------------- |
| **Docker Desktop Kubernetes** | One checkbox. Fine for basics. Single node.                                 |
| **kind** (Kubernetes in Docker) | Nodes are containers. Fast, multi-node, used by Kubernetes' own CI. Best for CI and realistic testing. |
| **k3d / k3s**                 | Lightweight distribution, fast start, includes Traefik and a local-path StorageClass. |
| **minikube**                  | Many drivers and add-ons, good for learning.                                |

```bash
# kind with one control-plane and two workers
cat > kind.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - { containerPort: 80, hostPort: 8080 }
  - role: worker
  - role: worker
EOF
kind create cluster --name shop --config kind.yaml
kubectl get nodes -o wide

# load a locally built image without pushing to a registry
kind load docker-image order-api:dev --name shop
```

### kubectl Basics

`kubectl` reads `~/.kube/config` (or `$KUBECONFIG`), which holds **clusters**, **users** (credentials) and **contexts** (cluster + user + default namespace).

```bash
kubectl config get-contexts
kubectl config use-context kind-shop
kubectl config set-context --current --namespace=shop

# AKS: fetch credentials (Entra ID-integrated clusters use kubelogin for tokens)
az aks get-credentials -g rg-shop -n aks-shop
kubelogin convert-kubeconfig -l azurecli
```

### The First Ten Commands

```bash
kubectl create namespace shop
kubectl create deployment web --image=nginx:1.27 --replicas=2 -n shop
kubectl expose deployment web --port=80 --target-port=80 -n shop

kubectl get pods -n shop -o wide            # which node, which IP
kubectl describe pod <pod> -n shop          # spec + status + EVENTS (read these first)
kubectl logs <pod> -n shop -f               # add -c <container> for multi-container pods
kubectl exec -it <pod> -n shop -- sh
kubectl port-forward svc/web 8081:80 -n shop   # http://localhost:8081

kubectl explain deployment.spec.strategy    # built-in API docs, any field
kubectl api-resources                       # every object type the cluster knows
```

### Productivity

```bash
alias k=kubectl
source <(kubectl completion bash)           # or zsh
complete -o default -F __start_kubectl k

# Generate YAML instead of hand-writing it from memory
kubectl create deployment order-api --image=contoso.azurecr.io/order-api:1.4.2 \
  --port=8080 --dry-run=client -o yaml > deployment.yaml
```

Worth installing: **kubectx/kubens** (switch context/namespace), **k9s** (terminal UI), **stern** (tail logs across pods), **kubectl krew** (plugin manager).

### Gotchas

- **Wrong context is the classic production incident.** Use a prompt that shows the current context, and separate kubeconfig files or tools like `kubie` for prod.
- **Default namespace.** Without `-n`, commands hit whatever namespace the context sets, often `default`. Pods "disappear" because you are looking in the wrong one.
- **kubectl version skew.** kubectl supports one minor version above or below the API server. Keep it close to the cluster version.

---

## 4. The Declarative Model and Reconciliation

### The Problem

Imperative commands (`kubectl scale`, `kubectl set image`, editing live objects) feel natural, but they leave no record of intended state. Six months later nobody knows why prod has 7 replicas and a different image than Git.

### Every Object Has the Same Shape

```yaml
apiVersion: apps/v1          # API group/version
kind: Deployment             # object type
metadata:
  name: order-api            # unique per kind per namespace
  namespace: shop
  labels: { app: order-api }
spec:                        # DESIRED state: what you write
  replicas: 3
  # ...
status:                      # OBSERVED state: what controllers write back. Never edit it.
  readyReplicas: 3
  observedGeneration: 7
```

- `spec` is your intent; `status` is reality.
- `metadata.generation` increments on every spec change. `status.observedGeneration` tells you whether the controller has processed it yet.
- `metadata.resourceVersion` gives optimistic concurrency: an update based on a stale version is rejected with a conflict.

### Reconciliation Loops

Every controller runs the same pattern:

```
 loop forever:
   desired = read spec
   actual  = observe the world
   if actual != desired:
       take one step toward desired
   write status
```

Consequences you will feel daily:

1. **Delete a pod owned by a Deployment and a new one appears.** That is not a bug; the ReplicaSet controller restored desired count.
2. **Changes are eventually consistent.** `kubectl apply` returns when the object is stored, not when the rollout is done. Use `kubectl rollout status` or `kubectl wait`.
3. **Level-triggered, not edge-triggered.** Controllers compare states, not events. If a controller misses an event (restart, network blip), the next loop still fixes things.
4. **Ownership and garbage collection.** A Pod's `metadata.ownerReferences` points at its ReplicaSet, which points at its Deployment. Deleting the Deployment cascades down.

### Imperative vs Declarative

| Style                         | Example                                    | Use for                                 |
| ----------------------------- | ------------------------------------------ | --------------------------------------- |
| Imperative command            | `kubectl create deployment ...`            | Experiments, generating YAML            |
| Imperative object config      | `kubectl create -f x.yaml` / `replace`     | Rarely                                  |
| **Declarative**               | `kubectl apply -f dir/` (or GitOps)        | **Everything real**                     |

### Server-Side Apply

`kubectl apply --server-side` lets the API server track **field ownership** (`managedFields`). If the HPA owns `spec.replicas` and your manifest also sets it, you get a conflict instead of a silent tug-of-war.

```bash
kubectl apply --server-side -f k8s/ --field-manager=ci
kubectl diff -f k8s/          # always diff before applying to a shared cluster
```

### Gotchas

- **Don't set `replicas` in the manifest when an HPA manages the Deployment.** Each apply resets the count, then the HPA scales it back. Omit the field.
- **`kubectl edit` in production is drift.** GitOps tools will revert it, or worse, the next CI apply will.
- **Immutable fields.** A Deployment's `spec.selector`, a Service's `clusterIP`, a Job's `template` can't be changed. You must delete and recreate.

---

## 5. Pods

### Core Concept

A **Pod** is the smallest deployable unit: one or more containers that are always scheduled together on the same node and share:

- **Network namespace**: one IP, one port space. Containers talk over `localhost`.
- **Volumes** declared at pod level.
- **Lifecycle**: they start and are deleted together.

This is exactly `docker run --network container:<app>` from the Docker handbook, formalised.

```
 ┌───────────────────── Pod (IP 10.244.1.17) ─────────────────────┐
 │                                                                 │
 │  pause container (holds the network namespace)                  │
 │                                                                 │
 │  ┌────────────────────┐        ┌───────────────────────┐        │
 │  │ order-api :8080    │◀──────▶│ otel-collector :4317  │        │
 │  │ (main container)   │localhost│ (sidecar)            │        │
 │  └────────┬───────────┘        └───────────┬───────────┘        │
 │           └──────── shared volume /tmp ────┘                    │
 └─────────────────────────────────────────────────────────────────┘
```

**One process per container, one app per pod.** Put two containers in the same pod only if they must share lifecycle and localhost (a proxy, a log shipper, a config reloader). The web front end and the API are separate pods, never the same pod.

### A Minimal Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-api
  namespace: shop
  labels: { app: order-api }
spec:
  containers:
    - name: order-api
      image: contoso.azurecr.io/order-api:1.4.2
      ports:
        - containerPort: 8080       # documentation, like EXPOSE
      env:
        - name: ASPNETCORE_ENVIRONMENT
          value: Production
```

You will almost never create bare Pods. If the node dies, a bare Pod is gone forever. Use a Deployment, StatefulSet, Job or DaemonSet, which create pods from a `template` and replace them.

### Pod Lifecycle

```
 Pending ──▶ Running ──▶ Succeeded  (all containers exited 0; Jobs)
    │            │
    │            └─────▶ Failed     (a container exited non-zero and won't restart)
    │
    └── stuck here = unschedulable, or image pull / volume mount in progress
```

`Pending`, `Running`, `Succeeded`, `Failed` are **pod phases**. The more useful detail is in **container states** (`Waiting`, `Running`, `Terminated`) with a `reason`:

| Reason you see                 | What it means                                                          |
| ------------------------------ | ---------------------------------------------------------------------- |
| `ContainerCreating`            | Pulling image, mounting volumes, setting up network                    |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name/tag, no registry credentials, registry unreachable |
| `CrashLoopBackOff`             | Container keeps exiting; kubelet waits 10s, 20s, 40s... up to 5 min between restarts |
| `CreateContainerConfigError`   | Referenced ConfigMap/Secret or key doesn't exist                       |
| `OOMKilled`                    | Exceeded memory limit (exit code 137)                                  |
| `Error` / `Completed`          | Exited non-zero / zero                                                 |

### Pod Conditions

`kubectl describe pod` shows conditions: `PodScheduled`, `Initialized`, `ContainersReady`, `Ready`. **Ready** is what Services care about: only Ready pods receive traffic.

### restartPolicy

- `Always` (default; the only option for Deployments): restart containers whenever they exit.
- `OnFailure`: restart only on non-zero exit (Jobs).
- `Never`: never restart (Jobs where you want to inspect the failed pod).

Restarts happen **in place on the same node**; the pod object stays, its `restartCount` increments. A pod is only replaced with a new one (new name, maybe new node) by its controller.

### Command and Args

| Dockerfile    | Pod spec    |
| ------------- | ----------- |
| `ENTRYPOINT`  | `command`   |
| `CMD`         | `args`      |

```yaml
containers:
  - name: tools
    image: contoso.azurecr.io/order-api:1.4.2
    command: ["dotnet", "OrderService.Api.dll"]
    args: ["--migrate-only"]
```

### Gotchas

- **Pods are cattle.** Never rely on a pod's name or IP; both change on every replacement.
- **`kubectl delete pod` is a valid fix, not a crime**, for a stuck pod owned by a controller. It's also how you trigger a fresh pull of a mutable tag (which you shouldn't be using).
- **`localhost` is shared within a pod.** Two containers in the same pod can't both bind 8080.

---

## 6. Labels, Selectors, Annotations and Namespaces

### Labels and Selectors

**Labels** are key/value pairs on any object. **Selectors** query them. They are the glue of Kubernetes: Deployments find their pods, Services find their endpoints, NetworkPolicies find their targets, all by label.

```yaml
metadata:
  labels:
    app.kubernetes.io/name: order-api
    app.kubernetes.io/instance: order-api-prod
    app.kubernetes.io/version: "1.4.2"
    app.kubernetes.io/component: api
    app.kubernetes.io/part-of: shop
    app.kubernetes.io/managed-by: helm
```

The `app.kubernetes.io/*` keys are the [recommended labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/); dashboards and tools understand them.

```bash
kubectl get pods -l app.kubernetes.io/name=order-api
kubectl get pods -l 'environment in (staging,prod),tier!=frontend'
kubectl get pods --show-labels
kubectl label pod <pod> debug=true          # add a label live
```

**Selector discipline:** a Deployment's selector should use stable labels only (name, instance). Never put `version` in a selector; the selector is immutable, and rolling updates need old and new pods to match the same Service.

### Annotations

Non-identifying metadata: tooling configuration, build info, hints for controllers. Not queryable by selectors.

```yaml
metadata:
  annotations:
    contoso.com/git-commit: 3f2c1ab
    contoso.com/owner: team-orders
    prometheus.io/scrape: "true"
```

### Namespaces

A **namespace** is a scope for names, RBAC, quotas, limit ranges and network policies. It is **not** a security or network boundary by itself: without NetworkPolicy, pods in different namespaces can talk freely.

```bash
kubectl get namespaces
# default, kube-system, kube-public, kube-node-lease always exist
```

Common layouts:

| Layout                              | Good for                                        |
| ----------------------------------- | ----------------------------------------------- |
| Namespace per team (`orders`, `payments`) | Multi-team shared clusters, RBAC per team |
| Namespace per app (`shop`)          | Small platforms                                 |
| Namespace per environment (`shop-dev`, `shop-test`) in one cluster | Non-prod only. Keep **prod in its own cluster** |

Some resources are **cluster-scoped**, not namespaced: Nodes, PersistentVolumes, StorageClasses, ClusterRoles, CRDs, Namespaces themselves.

```bash
kubectl api-resources --namespaced=false
```

### Gotchas

- **Deleting a namespace deletes everything in it**, including PVCs (and potentially their disks). Protect production namespaces with RBAC and policy.
- **A namespace stuck in `Terminating`** usually has a resource with a finalizer whose controller is gone. Find it with `kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns> --ignore-not-found`.
- **Label values** have limits: 63 characters, alphanumerics plus `-_.`. A full commit SHA fits; a semver with `+build` metadata does not.

---

## 7. Deployments and ReplicaSets

### Core Concept

A **Deployment** manages stateless replicated pods and their rollouts. It does this through **ReplicaSets**: each distinct pod template gets its own ReplicaSet, and the Deployment shifts replicas from the old one to the new one.

```
 Deployment order-api  (template hash changes on every spec.template edit)
     ├── ReplicaSet order-api-7d9c5b  (image 1.4.1)  replicas: 3 → 2 → 1 → 0  (kept for rollback)
     └── ReplicaSet order-api-5f8a2e  (image 1.4.2)  replicas: 0 → 1 → 2 → 3
                └── Pod order-api-5f8a2e-xk2p9
                └── Pod order-api-5f8a2e-m3n7q
                └── Pod order-api-5f8a2e-z8t4w
```

### A Production-Shaped Deployment

Fields are introduced over the next sections; this is where they end up.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
  namespace: shop
  labels:
    app.kubernetes.io/name: order-api
    app.kubernetes.io/part-of: shop
spec:
  # replicas omitted: owned by the HPA (section 20)
  revisionHistoryLimit: 5
  minReadySeconds: 10            # a new pod must stay Ready 10s before it counts as available
  progressDeadlineSeconds: 600   # mark the rollout failed if it makes no progress for 10 min
  selector:
    matchLabels:
      app.kubernetes.io/name: order-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%          # extra pods allowed above desired during rollout
      maxUnavailable: 0      # never drop below desired capacity
  template:
    metadata:
      labels:
        app.kubernetes.io/name: order-api
        app.kubernetes.io/version: "1.4.2"
    spec:
      serviceAccountName: order-api
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        runAsUser: 1654
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: order-api
          image: contoso.azurecr.io/order-api@sha256:4b1e...   # digest from CI
          ports:
            - { name: http, containerPort: 8080 }
          envFrom:
            - configMapRef: { name: order-api-config }
          resources:
            requests: { cpu: 250m, memory: 384Mi }
            limits:   { memory: 512Mi }
          startupProbe:
            httpGet: { path: /health/live, port: http }
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet: { path: /health/ready, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /health/live, port: http }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep: { seconds: 10 }
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - name: tmp
          emptyDir: {}
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app.kubernetes.io/name: order-api }
```

### Rollouts

A rollout starts whenever **`spec.template` changes** (image, env, resources, labels in the template). Changing `replicas` does not create a new ReplicaSet.

```bash
kubectl set image deploy/order-api order-api=contoso.azurecr.io/order-api:1.4.3 -n shop  # imperative; prefer Git
kubectl rollout status deploy/order-api -n shop --timeout=5m
kubectl rollout history deploy/order-api -n shop
kubectl rollout undo deploy/order-api -n shop                 # back to previous ReplicaSet
kubectl rollout undo deploy/order-api --to-revision=3 -n shop
kubectl rollout restart deploy/order-api -n shop              # new pods, same spec (adds an annotation)
kubectl rollout pause deploy/order-api -n shop                # batch several edits into one rollout
```

### Choosing maxSurge and maxUnavailable

| Setting                               | Behaviour                                       | When                                 |
| ------------------------------------- | ----------------------------------------------- | ------------------------------------ |
| `maxSurge: 25%`, `maxUnavailable: 25%` (default) | Fast, temporarily below capacity    | Non-critical, plenty of headroom     |
| `maxSurge: 1`, `maxUnavailable: 0`    | Slow, never below capacity, needs spare room for 1 pod | APIs under load              |
| `maxSurge: 0`, `maxUnavailable: 1`    | No extra capacity used                          | Tight quotas, licence-limited apps   |
| `type: Recreate`                      | Kill all, then start new. **Downtime.**         | Apps that can't run two versions at once (singleton consumers, schema incompatibility) |

`progressDeadlineSeconds` (default 600) marks the rollout `Progressing=False` if no progress happens; CI should fail on that (`kubectl rollout status` exits non-zero). Kubernetes does **not** roll back automatically; it just stops. Automatic rollback needs Argo Rollouts/Flagger ([section 28](#28-progressive-delivery-blue-green-and-canary)) or your pipeline.

`minReadySeconds` makes a new pod count as available only after being Ready for N seconds, catching apps that pass readiness and then crash.

### Rolling Update Walkthrough

The two knobs translate into two hard bounds the Deployment controller never crosses during a rollout:

```
 max pods in existence   = desired + maxSurge          (percent rounds UP)
 min pods available      = desired - maxUnavailable    (percent rounds DOWN)

 desired 10, maxSurge 25%, maxUnavailable 0   →  at most 13 pods, never fewer than 10 available
 desired 4,  maxSurge 25%, maxUnavailable 25% →  at most 5 pods,  never fewer than 3 available
```

Step by step for `order-api` at 4 replicas, `maxSurge: 1`, `maxUnavailable: 0`, image `1.4.1 → 1.4.2`:

```
 step  old RS (1.4.1)   new RS (1.4.2)   total  available  what the controller is waiting for
 ────  ──────────────   ──────────────   ─────  ─────────  ─────────────────────────────────────────
  0    ●●●●             -                 4       4        template changed → create new ReplicaSet
  1    ●●●●             ○                 5       4        new pod: pull, start, startupProbe, readiness
  2    ●●●●             ●                 5       5        Ready + minReadySeconds → counts as available
  3    ●●●◌             ●                 5→4     4        old pod: removed from endpoints, preStop, SIGTERM
  4    ●●●              ●○                5       4        surge again …
  …
  n    -                ●●●●              4       4        old RS scaled to 0 (kept for rollback)

 ● available   ○ starting / not yet available   ◌ terminating
```

What actually gates each step:

1. **Readiness** of the new pod (and `minReadySeconds`). A pod that never becomes Ready stalls the rollout; with `maxUnavailable: 0` the old pods keep serving, so a bad image is *stuck*, not *down*.
2. **Endpoint removal** of the old pod happens in parallel with `preStop` and SIGTERM. The `preStop` sleep ([section 12](#12-graceful-shutdown-and-zero-downtime-rollouts)) is what stops in-flight requests failing during step 3.
3. **Capacity for the surge pod.** If no node has room for the extra pod, it stays Pending until the cluster autoscaler adds a node, which can add minutes per step.
4. **`progressDeadlineSeconds`.** If nothing advances for that long, the Deployment gets `Progressing=False, reason=ProgressDeadlineExceeded` and `kubectl rollout status` exits non-zero. The rollout stays paused where it is; nothing rolls back by itself.

How other objects interact with a rollout:

| Object                | During a rolling update                                                              |
| --------------------- | ------------------------------------------------------------------------------------ |
| HPA                   | Scales the Deployment, which splits replicas proportionally across old and new ReplicaSets. Keep `replicas` out of the manifest or every apply fights the HPA. |
| PodDisruptionBudget   | **Not consulted.** Rollouts delete pods directly; only `maxUnavailable` protects you.  |
| Service / Gateway     | Sends traffic to any Ready pod with matching labels, so old and new versions serve side by side. |
| A second edit mid-rollout | Starts another ReplicaSet; the controller scales down the intermediate one too. Use `rollout pause`/`resume` to batch edits. |

A rollout check that belongs in every pipeline:

```bash
kubectl rollout status deploy/order-api -n shop --timeout=10m \
  || { kubectl rollout undo deploy/order-api -n shop; exit 1; }   # push model; GitOps reverts the commit instead
```

### Gotchas

- **Two versions run at the same time during a rolling update.** Database schema changes must be backward compatible (expand/contract migrations). This is the same constraint as App Service slot swaps, but now it's every deploy.
- **`kubectl rollout undo` creates drift** if Git still says the new version. In GitOps setups, revert the commit instead.
- **ConfigMap changes don't trigger a rollout** by themselves. See [section 9](#9-configmaps-and-secrets).

---

## 8. Services and Cluster DNS

### The Problem

Pods are replaced constantly and their IPs change. Clients need one stable name and address that always load-balances across the currently Ready pods.

### Core Concept

A **Service** gives a set of pods (selected by label) a stable virtual IP (ClusterIP) and DNS name. The **EndpointSlice** controller keeps a live list of Ready pod IPs behind it. **kube-proxy** (or eBPF in Cilium) on every node programs the routing so that traffic to the ClusterIP goes to one of those pods.

```
   notifier pod ── http://order-api.shop:80 ──▶ CoreDNS → 10.0.142.7 (ClusterIP, virtual)
                                                     │
                                       kube-proxy rules on the node pick one endpoint
                                     ┌───────────────┼────────────────┐
                                     ▼               ▼                ▼
                               10.244.1.17:8080 10.244.2.5:8080  10.244.3.9:8080   (Ready pods only)
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-api
  namespace: shop
spec:
  type: ClusterIP                # default
  selector:
    app.kubernetes.io/name: order-api
  ports:
    - name: http
      port: 80                   # what clients use
      targetPort: http           # named containerPort on the pod (8080)
```

### Service Types

| Type             | What you get                                                          | Use for                                   |
| ---------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| `ClusterIP`      | Internal virtual IP                                                   | Service-to-service (most Services)       |
| `NodePort`       | ClusterIP + a port (30000–32767) open on every node                   | Building blocks, bare-metal; rarely directly |
| `LoadBalancer`   | NodePort + a cloud load balancer (Azure Standard LB) with a public or private IP | Exposing TCP/UDP services; ingress controllers themselves |
| `ExternalName`   | DNS CNAME to an external host                                         | Aliasing an external dependency          |
| Headless (`clusterIP: None`) | No virtual IP; DNS returns pod IPs directly               | StatefulSets, client-side load balancing, gRPC |

```yaml
# Internal Azure load balancer (private IP in the VNet), e.g. for a legacy VM consumer
apiVersion: v1
kind: Service
metadata:
  name: order-api-internal
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "true"
spec:
  type: LoadBalancer
  selector: { app.kubernetes.io/name: order-api }
  ports: [{ port: 80, targetPort: http }]
```

### Cluster DNS

CoreDNS resolves:

| Name                                          | Resolves to                                |
| --------------------------------------------- | ------------------------------------------ |
| `order-api`                                   | Service in the **same** namespace          |
| `order-api.shop`                              | Service in namespace `shop`                |
| `order-api.shop.svc.cluster.local`            | Fully qualified                            |
| `redis-0.redis.shop.svc.cluster.local`        | One pod of a StatefulSet via headless Service |

A Service also gets an SRV record per named port (`_http._tcp.order-api.shop.svc.cluster.local`).

```bash
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup order-api.shop
kubectl get endpointslices -l kubernetes.io/service-name=order-api -n shop
```

### Gotchas

- **Service with no endpoints**: the selector doesn't match the pod labels, or no pod is Ready. `kubectl get endpointslices` is the first check for "connection refused / timeout to a Service".
- **The `ndots:5` problem.** Pods' `resolv.conf` uses `ndots:5`, so `api.contoso.com` (2 dots) is first tried as `api.contoso.com.shop.svc.cluster.local`, `...svc.cluster.local`, etc. That multiplies DNS queries for external names. Use FQDNs with a trailing dot for hot external calls, or lower `ndots` via `dnsConfig`. On AKS, consider the LocalDNS / node-local DNS cache.
- **Long-lived connections don't rebalance.** kube-proxy load-balances per connection, not per request. HTTP/2 and gRPC clients pin to one pod. Use client-side balancing with a headless Service, a service mesh, or set connection lifetimes (`SocketsHttpHandler.PooledConnectionLifetime` in .NET).
- **`targetPort` vs `port`**: clients use `port`; pods receive on `targetPort`. Mismatches are a frequent source of "connection refused".

---

## 9. ConfigMaps and Secrets

### The Principle

Same image in every environment; configuration injected at runtime ([Docker handbook section 8](../docker/docker-handbook.md#8-configuration-and-environment-variables)). In Kubernetes, configuration is stored as API objects and injected as **environment variables** or **files**.

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-api-config
  namespace: shop
data:
  ASPNETCORE_ENVIRONMENT: Production
  ConnectionStrings__Redis: redis.shop.svc.cluster.local:6379
  OTEL_SERVICE_NAME: order-api
  Logging__LogLevel__Default: Information
  appsettings.Production.json: |
    {
      "Features": { "NewCheckout": true },
      "Orders": { "MaxItems": 50 }
    }
```

```yaml
containers:
  - name: order-api
    envFrom:                                   # every key becomes an env var
      - configMapRef: { name: order-api-config }
    env:
      - name: POD_NAME                         # Downward API: pod metadata as env
        valueFrom: { fieldRef: { fieldPath: metadata.name } }
      - name: MEMORY_LIMIT
        valueFrom: { resourceFieldRef: { resource: limits.memory } }
    volumeMounts:
      - name: appsettings
        mountPath: /app/appsettings.Production.json
        subPath: appsettings.Production.json   # mount a single file over the image's file
        readOnly: true
volumes:
  - name: appsettings
    configMap:
      name: order-api-config
      items:
        - key: appsettings.Production.json
          path: appsettings.Production.json
```

### Env Vars vs Mounted Files

| Aspect                     | Env vars                                  | Mounted volume                                        |
| -------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| Updates when ConfigMap changes | **Never** (needs pod restart)        | Yes, eventually (~1 min), **except with `subPath`**   |
| Leaks via                  | `/proc/<pid>/environ`, crash dumps, logs  | File permissions                                      |
| Best for                   | Simple settings                           | Larger config, certificates, secrets, hot reload      |

### Secret

A Secret is a ConfigMap whose values are base64-encoded and handled a bit more carefully (not printed by `describe`, stored in tmpfs on the node when mounted, can be encrypted at rest in etcd).

```bash
kubectl create secret generic order-api-secrets -n shop \
  --from-literal=ConnectionStrings__OrdersDb='Server=...;Authentication=Active Directory Workload Identity' \
  --dry-run=client -o yaml
```

```yaml
envFrom:
  - secretRef: { name: order-api-secrets }
```

Other built-in types: `kubernetes.io/tls` (certificate + key), `kubernetes.io/dockerconfigjson` (registry pull credentials).

**Base64 is encoding, not encryption.** Anyone with `get secret` RBAC in the namespace can read them, and anyone who can create a pod in the namespace can mount them. Rules:

- Restrict `secrets` RBAC tightly ([section 23](#23-security-rbac-serviceaccounts-and-pod-security)).
- Enable etcd encryption with KMS (AKS: Key Vault KMS).
- **Never commit Secret manifests to Git.** Use Key Vault via the Secrets Store CSI driver ([section 24](#24-identity-and-secrets-on-azure)), External Secrets Operator, or Sealed Secrets/SOPS.
- Best of all, **avoid secrets**: use Workload Identity so the app gets Entra ID tokens for Azure SQL, Service Bus, Storage and Key Vault without any stored credential.

### Rolling Pods When Config Changes

Since env vars don't refresh, change something in the pod template when the config changes:

```yaml
# Kustomize configMapGenerator appends a content hash to the name (order-api-config-7g8h2k),
# and rewrites references, so a config change = template change = rollout.
configMapGenerator:
  - name: order-api-config
    envs: [config/prod.env]
```

```yaml
# Helm: checksum annotation in the pod template
template:
  metadata:
    annotations:
      checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

Alternatively, tools like Reloader watch ConfigMaps/Secrets and restart Deployments that reference them.

### Gotchas

- **`CreateContainerConfigError`**: referenced ConfigMap/Secret or key missing. Mark optional ones with `optional: true`.
- **1 MiB size limit** per ConfigMap/Secret (etcd object limit). Not a place for large files.
- **`subPath` mounts never update.** Fine for immutable config; don't rely on hot reload with them.
- **Immutable ConfigMaps** (`immutable: true`) protect against accidental edits and reduce API server load at scale. Pair with name hashing.

---

# Part II: Running Real Applications (Intermediate)

## 10. Probes: Startup, Readiness, Liveness

### The Problem

A process that is running is not necessarily working. An API can be up but still warming caches, deadlocked on a thread pool, or unable to reach the database. Kubernetes needs to know three different things, and confusing them is one of the most common causes of self-inflicted outages.

### Three Probes, Three Questions

| Probe            | Question                                      | On failure                                    | Should check                                  |
| ---------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| **startupProbe** | Has the app finished starting?                | Keep waiting; after `failureThreshold`, restart | Process is up (same endpoint as liveness)  |
| **readinessProbe** | Can this pod take traffic right now?        | Removed from Service endpoints; **no restart** | App ready; critical local dependencies       |
| **livenessProbe** | Is this process wedged beyond recovery?      | **Container restarted**                       | Process only. **Never external dependencies** |

Liveness and readiness don't run until the startup probe succeeds. Readiness runs for the whole life of the pod, not just at start.

```yaml
startupProbe:                 # up to 30 x 2s = 60s to start
  httpGet: { path: /health/live, port: http }
  periodSeconds: 2
  failureThreshold: 30
readinessProbe:
  httpGet: { path: /health/ready, port: http }
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 2         # out of rotation after ~10s of failures
livenessProbe:
  httpGet: { path: /health/live, port: http }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3         # restart after ~30s wedged
```

Probe mechanisms: `httpGet` (2xx/3xx = success), `tcpSocket`, `grpc` (gRPC health protocol), `exec` (command exit code; needs a shell or binary in the image, so avoid with chiseled images).

### ASP.NET Core Endpoints

The same endpoints from the Docker handbook, with tags separating liveness from readiness:

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddSqlServer(builder.Configuration.GetConnectionString("OrdersDb")!, tags: ["ready"])
    .AddRedis(builder.Configuration.GetConnectionString("Redis")!, tags: ["ready"]);

app.MapHealthChecks("/health/live",  new() { Predicate = r => r.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
```

Readiness that checks a shared dependency is a judgement call: if SQL is down, **every** pod goes unready and the Service has zero endpoints, which turns a degraded API into a hard 503. Check dependencies the pod can't function without, keep timeouts short, and consider caching the result for a few seconds so probes don't hammer the database.

### Gotchas

- **Liveness that checks the database** turns a database blip into a cluster-wide restart storm. This is the number one probe mistake.
- **No startup probe on a slow-starting app** + an aggressive liveness probe = killed before it ever starts, forever (`CrashLoopBackOff` with exit code 137 and "Liveness probe failed" events).
- **Probe timeouts under CPU throttling.** A CPU-limited pod under load answers probes slowly; `timeoutSeconds: 1` (the default) causes false failures. Use 2–5s and enough CPU.
- **Dockerfile `HEALTHCHECK` is ignored** by Kubernetes.
- **Readiness flapping** with `failureThreshold: 1` causes constant endpoint churn. Allow 2–3 failures.

---

## 11. Resources: Requests, Limits and QoS

### The Problem

Without resource settings, the scheduler packs pods blindly, a memory leak in one pod starves its neighbours, and the autoscalers have nothing to reason about. With wrong settings you get OOMKills, CPU throttling, or a cluster that's 80% "allocated" and 15% used.

### Requests vs Limits

| Field       | Used by                      | CPU                                          | Memory                                   |
| ----------- | ---------------------------- | -------------------------------------------- | ---------------------------------------- |
| **requests** | **Scheduler** (placement) and HPA (% utilisation) | Guaranteed share under contention (cgroup weight) | Used for placement and eviction ranking |
| **limits**  | **Kernel** (cgroups) at runtime | Throttled when exceeded (CFS quota)       | **OOMKilled** when exceeded              |

```yaml
resources:
  requests:
    cpu: 250m          # 0.25 of a core; 1000m = 1 vCPU
    memory: 384Mi      # Mi = mebibytes. "384M" is megabytes; don't mix them up
  limits:
    memory: 512Mi
    # no CPU limit: see below
```

The scheduler places a pod only on a node whose **allocatable** capacity minus the sum of existing **requests** fits the new pod's requests. Actual usage is irrelevant to scheduling.

```bash
kubectl describe node <node> | sed -n '/Allocated resources/,/Events/p'
kubectl top pods -n shop --containers      # needs metrics-server (installed on AKS)
kubectl top nodes
```

### QoS Classes

| Class          | Rule                                                        | Eviction order under node pressure |
| -------------- | ----------------------------------------------------------- | ---------------------------------- |
| **Guaranteed** | Every container has requests == limits for CPU and memory   | Last                               |
| **Burstable**  | At least one request or limit set, not Guaranteed            | Middle (by how far over request)  |
| **BestEffort** | Nothing set                                                 | **First**                          |

### Recommended Defaults

- **Memory: set request and limit, and keep them close (or equal).** Memory can't be reclaimed without killing; a pod using far more than its request is the first eviction candidate when the node runs low.
- **CPU: set a request; think hard before setting a limit.** CPU limits cause throttling even when the node is idle, which shows up as latency spikes and probe timeouts. Many teams set CPU requests only. Set limits where you need hard isolation (multi-tenant clusters) or predictable cost.
- **Measure, then size.** Start from load-test data or VPA recommendations ([section 20](#20-autoscaling-hpa-vpa-keda-and-node-scaling)), not guesses.

### .NET and Node Under Kubernetes Limits

Everything from the [Docker handbook's resource section](../docker/docker-handbook.md#17-resource-limits-and-runtime-memory-behavior) applies, plus a Kubernetes-specific twist:

- **.NET sizes itself from limits, not requests.** `Environment.ProcessorCount` comes from the CPU **limit** (cgroup quota). With **no CPU limit**, .NET sees **all of the node's cores**: a 250m-request pod on a 16-core node starts 16 Server GC heaps and a large thread pool. Set `DOTNET_PROCESSOR_COUNT` (e.g. to `2`) or use `DOTNET_GCHeapCount`, or enable DATAS (default for Server GC from .NET 9) so the GC adapts.
- **The GC heap hard limit defaults to 75% of the memory limit.** Native memory, thread stacks and the JIT need the rest.
- **Node.js doesn't read cgroup limits for its old-space heap on older versions.** Set `--max-old-space-size` (or `NODE_OPTIONS=--max-old-space-size=384`) to ~75% of the memory limit.

```yaml
env:
  - name: DOTNET_PROCESSOR_COUNT
    value: "2"
  - name: DOTNET_GCHeapHardLimitPercent
    value: "0x4B"          # hex 75
```

### LimitRange and ResourceQuota

Namespace guardrails so nobody deploys BestEffort pods or consumes the whole cluster:

```yaml
apiVersion: v1
kind: LimitRange
metadata: { name: defaults, namespace: shop }
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 100m, memory: 128Mi }   # applied when a container sets nothing
      default:        { memory: 256Mi }               # default limit
      max:            { memory: 4Gi }
---
apiVersion: v1
kind: ResourceQuota
metadata: { name: shop-quota, namespace: shop }
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.memory: 60Gi
    pods: "200"
    persistentvolumeclaims: "20"
    services.loadbalancers: "2"
```

### In-Place Resize

Newer Kubernetes versions can change a running pod's CPU/memory without recreating it (`kubectl patch pod ... --subresource resize`). It's useful, but Deployments still roll pods when you change the template; treat in-place resize as an operational tool and a VPA feature, not a deployment mechanism.

### Gotchas

- **OOMKilled with "plenty of memory on the node"**: the limit is per container, node capacity is irrelevant.
- **Pod `Pending` with `Insufficient cpu`** while `kubectl top nodes` shows idle CPU: requests are what count. Lower inflated requests or add nodes.
- **Init containers and sidecars count.** A pod's effective request includes the larger of the biggest init container and the sum of app containers plus sidecars.
- **Node allocatable < VM size.** AKS reserves CPU and memory for the kubelet, OS and eviction threshold. A 4 vCPU / 16 GiB node gives noticeably less to pods.

---

## 12. Graceful Shutdown and Zero-Downtime Rollouts

### The Problem

Your app handles SIGTERM perfectly ([Docker handbook section 16](../docker/docker-handbook.md#16-process-lifecycle-pid-1-signals-graceful-shutdown)). Yet every rollout still produces a few 502s. The cause is a race inside Kubernetes itself.

### The Termination Race

When a pod is deleted, two things happen **in parallel**:

```
 kubectl delete pod / rolling update removes pod
          │
          ├──▶ Path A: kubelet runs preStop hook, then sends SIGTERM to containers
          │
          └──▶ Path B: EndpointSlice controller removes pod IP from the Service
                       → kube-proxy on every node updates rules
                       → ingress controller / Azure App Gateway updates its backend list
```

Path B is eventually consistent and takes seconds. If the app exits on SIGTERM before every proxy has stopped routing to it, the tail of requests hits a closed socket.

### The Fix: preStop Delay + Nested Timeouts

```yaml
spec:
  terminationGracePeriodSeconds: 45     # total budget: preStop + app drain
  containers:
    - name: order-api
      lifecycle:
        preStop:
          sleep: { seconds: 10 }        # keep serving while endpoints propagate
```

The native `sleep` action needs no shell, so it works with chiseled/distroless images. On older clusters without it, the fallback is `exec: { command: ["sleep", "10"] }`, which needs a `sleep` binary in the image.

```
 t=0    pod marked Terminating; endpoints start being removed; preStop sleep starts
 t=10   preStop done → SIGTERM → app stops accepting, drains in-flight (≤ 25s ShutdownTimeout)
 t=35   app exits 0
 t=45   SIGKILL deadline (never reached if the app is well-behaved)

 preStop (10s) + app drain (25s)  <  terminationGracePeriodSeconds (45s)
```

The grace period clock **includes** the preStop hook.

### Rollout Checklist for Zero Downtime

1. Readiness probe that reflects real readiness (new pods get traffic only when ready).
2. `maxUnavailable: 0` and `maxSurge` ≥ 1 (capacity never drops).
3. `preStop` sleep longer than endpoint propagation (5–15s; longer behind Azure Application Gateway, whose health probes and backend updates are slower).
4. App handles SIGTERM, drains, exits within its timeout.
5. `terminationGracePeriodSeconds` > preStop + drain.
6. PodDisruptionBudget for node drains ([section 21](#21-availability-pdbs-zones-and-disruptions)).
7. Backward-compatible database and message schemas (two versions run at once).
8. Clients retry idempotent requests with backoff.

### Workers and Queue Consumers

For `notifier` (Service Bus/Redis consumer), there is no endpoint race; what matters is finishing or abandoning the in-flight message within the grace period. Size `terminationGracePeriodSeconds` to the longest message processing time, and make handlers idempotent: a SIGKILL mid-message means redelivery.

### Gotchas

- **Long-running requests** (file uploads, streaming, SignalR/WebSockets) need a much longer grace period or a client-reconnect strategy.
- **Spot nodes** give about 30 seconds' notice before eviction; design spot workloads for abrupt termination.
- **Jobs and the grace period**: a Job pod killed during a node drain restarts from scratch. Make batch steps checkpointable.

---

## 13. Ingress and Gateway API

### The Problem

A `LoadBalancer` Service per app means one public IP and one Azure LB rule set per app, no host/path routing, no TLS termination, no shared WAF. You want one entry point that routes `shop.contoso.com/` to `web` and `shop.contoso.com/api` to `order-api`.

### Ingress (the Original API)

An **Ingress** object declares HTTP routing rules; an **ingress controller** (nginx, Traefik, Azure Application Gateway Ingress Controller, ...) watches Ingress objects and configures a proxy.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: shop
spec:
  ingressClassName: webapprouting.kubernetes.azure.com   # AKS application routing add-on
  tls:
    - hosts: [shop.contoso.com]
      secretName: shop-tls
  rules:
    - host: shop.contoso.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: { service: { name: order-api, port: { name: http } } }
          - path: /
            pathType: Prefix
            backend: { service: { name: web, port: { number: 80 } } }
```

Ingress' weakness: anything beyond host/path routing (rewrites, timeouts, header matching, canary weights, CORS) lives in **controller-specific annotations**, which aren't portable and are a frequent source of security issues. The community `ingress-nginx` project has also been retired, so new designs should prefer Gateway API or a supported managed controller.

### Gateway API (the Successor)

Gateway API splits responsibilities by role and makes advanced routing first-class and portable:

```
 GatewayClass   (infra provider: "which implementation")         → platform team / cloud
     │
 Gateway        (listeners: ports, hostnames, TLS certs)         → platform team
     │   allowedRoutes: namespaces with label shared-gateway=true
 HTTPRoute      (routing rules for an app)                       → app team, in their namespace
     │
 Service
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: gateway-infra
spec:
  gatewayClassName: azure-alb-external        # Application Gateway for Containers
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.contoso.com"
      tls:
        certificateRefs: [{ name: wildcard-contoso-tls }]
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels: { shared-gateway: "true" }
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: shop
spec:
  parentRefs:
    - { name: public, namespace: gateway-infra }
  hostnames: [shop.contoso.com]
  rules:
    - matches: [{ path: { type: PathPrefix, value: /api } }]
      backendRefs:
        - { name: order-api, port: 80, weight: 90 }
        - { name: order-api-canary, port: 80, weight: 10 }   # built-in traffic splitting
      timeouts: { request: 30s }
    - backendRefs: [{ name: web, port: 80 }]
```

### Choosing on AKS

| Option                                         | Notes                                                                    |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| **Application Gateway for Containers (AGC)**   | Azure-managed L7 LB outside the cluster, Gateway API and Ingress, WAF, traffic splitting. Strategic choice for new AKS ingress. |
| **Application routing add-on**                 | AKS-managed ingress controller, integrates with Azure DNS and Key Vault certificates. Simple default. |
| Application Gateway Ingress Controller (AGIC)  | Older; AGC supersedes it for new designs.                                |
| Self-managed (Envoy Gateway, Traefik, Istio ingress) | Full control; you own upgrades and CVEs.                          |
| Azure Front Door in front                      | Global entry, WAF, CDN, with Private Link to an internal gateway.        |

### TLS Certificates

- **cert-manager** + Let's Encrypt (ACME) or an internal CA issues certificates into Secrets and renews them automatically.
- On Azure, store certificates in **Key Vault** and let the application routing add-on or AGC reference them, so rotation happens in one place.

### Gotchas

- **Forwarded headers.** The app sits behind at least one proxy; configure `ForwardedHeadersOptions` in ASP.NET Core ([Docker handbook section 25](../docker/docker-handbook.md#25-stateful-pitfalls-for-net-apps-in-containers)), or redirects and auth callbacks use `http://` and the wrong host.
- **Default request timeouts and body size limits** differ per controller (nginx: 60s and 1 MiB defaults). Large uploads fail with 413.
- **Path rewriting**: `/api/orders` reaches the app as `/api/orders` unless you rewrite. Either use `UsePathBase("/api")` or configure a URL rewrite filter on the route.

---

## 14. Storage: Volumes, PVs, PVCs and StorageClasses

### The Problem

Container filesystems are ephemeral. Some workloads (Redis with persistence, a self-hosted RabbitMQ, a Prometheus server) need storage that survives pod restarts and rescheduling to other nodes.

### Volume Types You'll Actually Use

| Volume                     | Lifetime            | Use for                                                       |
| -------------------------- | ------------------- | ------------------------------------------------------------- |
| `emptyDir`                 | Pod                 | `/tmp`, caches, sharing files between containers in a pod     |
| `emptyDir: {medium: Memory}` | Pod (RAM, counts toward memory limit) | Scratch space that must not touch disk     |
| `configMap` / `secret`     | Object              | Config files, certificates                                    |
| `projected`                | Object              | Combining ConfigMap + Secret + ServiceAccount token + Downward API in one mount |
| `persistentVolumeClaim`    | **Independent of the pod** | Durable data                                           |
| `csi` (Secrets Store)      | Pod                 | Key Vault secrets as files ([section 24](#24-identity-and-secrets-on-azure)) |
| `hostPath`                 | Node                | Node agents only. **Security risk; block it by policy for apps.** |

### PV, PVC, StorageClass

```
 Pod ──uses──▶ PersistentVolumeClaim ("I need 20Gi, RWO, managed-csi-premium")   ← app team, namespaced
                     │ bound to
                     ▼
               PersistentVolume (an actual Azure Disk, 20Gi)                       ← cluster-scoped
                     ▲ provisioned dynamically by
               StorageClass (CSI driver disk.csi.azure.com, Premium_LRS / PremiumV2) ← platform team
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: shop
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: managed-csi-premium
  resources:
    requests:
      storage: 20Gi
```

### Access Modes and Azure Backends

| Access mode           | Meaning                                    | Azure backend                                |
| --------------------- | ------------------------------------------ | -------------------------------------------- |
| `ReadWriteOnce` (RWO) | Mounted read-write by **one node**         | Azure Disk (Premium SSD, Premium SSD v2, Ultra) |
| `ReadWriteOncePod`    | One **pod** only                           | Azure Disk                                    |
| `ReadWriteMany` (RWX) | Many nodes read-write                      | Azure Files (SMB/NFS), Azure NetApp Files, Blob (NFS/blobfuse) |
| `ReadOnlyMany` (ROX)  | Many nodes read-only                       | Azure Files, Blob                             |

AKS ships StorageClasses such as `managed-csi`, `managed-csi-premium`, `azurefile-csi`, `azurefile-csi-premium`.

### Important StorageClass Settings

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: premium-retain }
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_ZRS             # zone-redundant disk: can attach in any zone
reclaimPolicy: Retain              # keep the disk when the PVC is deleted (default: Delete)
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer   # create the disk in the zone where the pod is scheduled
```

### Snapshots and Backup

`VolumeSnapshot` objects (CSI snapshot controller) take point-in-time disk snapshots. For cluster-level backup of objects and volumes, use **Azure Backup for AKS** or Velero.

### Gotchas

- **Azure Disks are zonal (LRS).** A pod whose disk is in zone 1 can only run on nodes in zone 1. If zone 1 has no capacity, the pod stays `Pending`. Use ZRS disks, `WaitForFirstConsumer`, and node pools across zones.
- **Multi-Attach errors** during rollouts: a Deployment with an RWO volume and `RollingUpdate` tries to start the new pod on another node while the old one still holds the disk. Use a StatefulSet or `strategy: Recreate`.
- **Disk attach limits** per VM size (e.g. 8–64 data disks). Many small PVCs per node can hit it.
- **Azure Files permissions**: SMB mounts ignore `chown`; set `uid`/`gid` via mount options. Apps that need POSIX semantics (databases) should not use SMB.
- **Prefer managed data services.** Azure SQL, Cosmos DB, Azure Cache for Redis, Service Bus are almost always better than running stateful systems in the cluster. Run state in Kubernetes when you have a reason and an operator for it.

---

## 15. Workload Types: StatefulSet, DaemonSet, Job, CronJob

### Which Controller?

| Need                                                       | Controller     |
| ---------------------------------------------------------- | -------------- |
| Stateless replicas, any pod is interchangeable             | **Deployment** |
| Stable identity, stable storage per replica, ordered start | **StatefulSet** |
| One pod per node (agents)                                  | **DaemonSet**  |
| Run to completion                                          | **Job**        |
| Run to completion on a schedule                            | **CronJob**    |

### StatefulSet

Gives each replica a **stable name** (`redis-0`, `redis-1`), a **stable DNS name** via a headless Service, and its **own PVC** that follows it across rescheduling.

```yaml
apiVersion: v1
kind: Service
metadata: { name: redis, namespace: shop }
spec:
  clusterIP: None                     # headless: DNS returns pod IPs
  selector: { app.kubernetes.io/name: redis }
  ports: [{ name: redis, port: 6379 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: redis, namespace: shop }
spec:
  serviceName: redis
  replicas: 1
  selector:
    matchLabels: { app.kubernetes.io/name: redis }
  template:
    metadata:
      labels: { app.kubernetes.io/name: redis }
    spec:
      containers:
        - name: redis
          image: contoso.azurecr.io/mirror/redis:7.4-alpine
          args: ["--appendonly", "yes"]
          ports: [{ name: redis, containerPort: 6379 }]
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits:   { memory: 256Mi }
          volumeMounts:
            - { name: data, mountPath: /data }
  volumeClaimTemplates:               # one PVC per replica: data-redis-0, data-redis-1...
    - metadata: { name: data }
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: managed-csi-premium
        resources: { requests: { storage: 10Gi } }
```

Behaviour:

- Pods start in order `0, 1, 2` and stop in reverse (unless `podManagementPolicy: Parallel`).
- `redis-0.redis.shop.svc.cluster.local` always points to replica 0.
- **PVCs are not deleted** when you scale down or delete the StatefulSet (configurable via `persistentVolumeClaimRetentionPolicy`).
- A StatefulSet does **not** make an app clustered. Replication, failover and leader election are the app's (or operator's) job.

### DaemonSet

One pod per (matching) node: log collectors, metrics agents, CSI node plugins, security agents. Most of these come with AKS add-ons; you'll write few yourself.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata: { name: node-agent, namespace: monitoring }
spec:
  selector: { matchLabels: { app: node-agent } }
  template:
    metadata: { labels: { app: node-agent } }
    spec:
      tolerations:
        - operator: Exists          # run on tainted nodes too (system pool, GPU pool)
      containers:
        - name: agent
          image: contoso.azurecr.io/node-agent:2.1.0
          resources: { requests: { cpu: 50m, memory: 64Mi }, limits: { memory: 128Mi } }
```

### Job: Database Migrations

The Docker handbook's `migrator` service becomes a Job:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: order-db-migrate-1-4-2           # unique per release: Job templates are immutable
  namespace: shop
spec:
  backoffLimit: 2                        # retries before marking Failed
  activeDeadlineSeconds: 600             # hard timeout
  ttlSecondsAfterFinished: 86400         # auto-clean after a day
  template:
    metadata:
      labels: { azure.workload.identity/use: "true" }
    spec:
      serviceAccountName: order-api
      restartPolicy: Never
      containers:
        - name: migrate
          image: contoso.azurecr.io/order-api-migrator@sha256:9a2c...   # EF Core migration bundle
          envFrom: [{ configMapRef: { name: order-api-config } }]
```

```bash
kubectl apply -f job.yaml
kubectl wait --for=condition=complete job/order-db-migrate-1-4-2 -n shop --timeout=10m
kubectl logs job/order-db-migrate-1-4-2 -n shop
```

Ordering "migrate before deploy" is done by the pipeline, Helm hooks (`helm.sh/hook: pre-upgrade`) or Argo CD sync waves. Kubernetes itself has no cross-object ordering.

Parallel Jobs (`completions`, `parallelism`, `completionMode: Indexed`) fan batch work out across pods, each getting `JOB_COMPLETION_INDEX`.

### CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: order-cleanup, namespace: shop }
spec:
  schedule: "0 2 * * *"
  timeZone: Europe/London                # otherwise the controller's time zone (UTC on AKS)
  concurrencyPolicy: Forbid              # skip if the previous run is still going
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: cleanup
              image: contoso.azurecr.io/order-api:1.4.2
              args: ["cleanup", "--older-than", "90d"]
```

This replaces in-app timers and `IHostedService` schedulers, which run N times with N replicas ([Docker handbook section 25](../docker/docker-handbook.md#25-stateful-pitfalls-for-net-apps-in-containers)).

### Gotchas

- **CronJobs can run twice or be skipped.** The controller guarantees "about once". Jobs must be idempotent.
- **Failed Job pods pile up** with `restartPolicy: Never`; set `ttlSecondsAfterFinished`.
- **A Job whose sidecar never exits never completes.** Use native sidecars ([section 16](#16-init-containers-and-sidecars)), which are terminated automatically when the main container finishes.

---

## 16. Init Containers and Sidecars

### Init Containers

Run **to completion, in order, before** app containers start. If one fails, the pod restarts it (per `restartPolicy`). Use for prerequisites that must hold before the app runs.

```yaml
spec:
  initContainers:
    - name: wait-for-redis
      image: contoso.azurecr.io/mirror/busybox:1.36
      command: ["sh", "-c", "until nc -z redis 6379; do echo waiting; sleep 2; done"]
    - name: render-config
      image: contoso.azurecr.io/config-renderer:1.0
      volumeMounts: [{ name: config, mountPath: /out }]
  containers:
    - name: order-api
      volumeMounts: [{ name: config, mountPath: /app/config, readOnly: true }]
  volumes:
    - name: config
      emptyDir: {}
```

Prefer app-level retries over "wait-for" init containers: init containers only check once at start, but dependencies can fail any time later.

### Native Sidecars

A sidecar is a helper container that runs alongside the app for the pod's whole life: an OpenTelemetry collector, a proxy, a log forwarder, a token refresher. Kubernetes now models these as **init containers with `restartPolicy: Always`**:

```yaml
spec:
  initContainers:
    - name: otel-collector
      image: contoso.azurecr.io/mirror/otel-collector:0.115.0
      restartPolicy: Always           # this makes it a sidecar
      ports: [{ containerPort: 4317 }]
      readinessProbe:
        httpGet: { path: /, port: 13133 }
  containers:
    - name: order-api
      env:
        - { name: OTEL_EXPORTER_OTLP_ENDPOINT, value: http://localhost:4317 }
```

What native sidecars fix compared with "just another container":

| Problem with plain extra containers                | Native sidecar behaviour                                        |
| -------------------------------------------------- | --------------------------------------------------------------- |
| App starts before proxy/collector is ready          | Sidecar starts (and becomes ready) before later init and app containers |
| Job never completes because sidecar keeps running   | Sidecars are stopped after the main containers exit             |
| Sidecar killed before the app on shutdown           | Sidecars stop **after** app containers, in reverse order        |

### Ambassador and Adapter Patterns

- **Ambassador**: a sidecar that proxies outbound traffic (e.g. a local Redis proxy, a cloud SQL proxy).
- **Adapter**: a sidecar that transforms output (e.g. exposes legacy metrics in Prometheus format).

Both are interview vocabulary; in practice, most of this is now handled by service meshes, OpenTelemetry and node-level agents.

---

## 17. Packaging: Kustomize and Helm

### The Problem

You have 15 YAML files per service, and dev, test and prod differ in replicas, resources, hostnames and image tags. Copy-pasting per environment drifts within a week.

### Kustomize: Patch-Based, No Templates

Built into kubectl (`kubectl apply -k`). A `base` holds plain manifests; `overlays` patch them.

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── httproute.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── dev.env
    └── prod/
        ├── kustomization.yaml
        ├── prod.env
        └── patch-resources.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [deployment.yaml, service.yaml, httproute.yaml]
labels:
  - pairs: { app.kubernetes.io/part-of: shop }
    includeSelectors: false
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop
resources: [../../base, hpa.yaml, pdb.yaml]
images:
  - name: contoso.azurecr.io/order-api
    digest: sha256:4b1e...                 # CI updates this line
configMapGenerator:
  - name: order-api-config
    envs: [prod.env]
patches:
  - path: patch-resources.yaml
  - target: { kind: HTTPRoute, name: shop }
    patch: |
      - op: replace
        path: /spec/hostnames/0
        value: shop.contoso.com
```

```bash
kubectl kustomize k8s/overlays/prod          # render
kubectl diff -k k8s/overlays/prod
kubectl apply -k k8s/overlays/prod
cd k8s/overlays/prod && kustomize edit set image contoso.azurecr.io/order-api@sha256:...
```

### Helm: Templated Packages

A **chart** is templates + default `values.yaml`; a **release** is an installed instance with tracked revisions.

```
charts/order-api/
├── Chart.yaml
├── values.yaml
├── values-prod.yaml
└── templates/
    ├── _helpers.tpl
    ├── deployment.yaml
    ├── service.yaml
    ├── hpa.yaml
    └── job-migrate.yaml
```

```yaml
# templates/deployment.yaml (excerpt)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "order-api.fullname" . }}
  labels: {{- include "order-api.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  template:
    spec:
      containers:
        - name: order-api
          image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

```bash
helm lint charts/order-api
helm template order-api charts/order-api -f values-prod.yaml          # render locally
helm upgrade --install order-api charts/order-api -n shop \
  -f charts/order-api/values-prod.yaml --set image.digest=sha256:4b1e... \
  --atomic --timeout 10m                                               # roll back automatically on failure
helm history order-api -n shop
helm rollback order-api 12 -n shop

# charts as OCI artifacts in ACR
helm push order-api-1.4.2.tgz oci://contoso.azurecr.io/helm
```

A complete chart, with per-region values for a multi-region deployment, is built in [section 34](#34-end-to-end-multi-region-aks-behind-azure-traffic-manager).

### Which One?

| Situation                                                          | Choose                              |
| ------------------------------------------------------------------ | ----------------------------------- |
| Your own services, a few environment differences                   | **Kustomize**                       |
| Installing third-party software (cert-manager, KEDA, Prometheus)  | **Helm** (that's how it's shipped)  |
| Sharing one reusable chart across many similar internal services   | Helm (a "golden" app chart)         |
| Both                                                               | Helm chart rendered, then Kustomize post-patches (Argo CD and Flux support this) |

### Gotchas

- **Helm templating whitespace** (`nindent`, `toYaml`) is the main source of broken charts. Always `helm template` and validate in CI (`kubeconform`).
- **Helm hooks** (pre-install Jobs) are not tracked like normal resources; failed hook Jobs need `helm.sh/hook-delete-policy`.
- **Don't store secrets in values files.** Reference Key Vault or ExternalSecrets instead.
- **Kustomize `images:` only rewrites matching names exactly.** A typo silently leaves the base tag.

---

## 18. Developer Workflow: Inner Loop on Kubernetes

### Option A: Run Locally, Cluster Dependencies Elsewhere

Most of the time, keep using `dotnet watch` / `npm run dev` and Docker Compose for dependencies ([Docker handbook section 13](../docker/docker-handbook.md#13-developer-workflow-hot-reload-debugging-dev-containers)). Kubernetes is the deployment target, not necessarily the dev environment.

### Option B: Local Cluster With a Rebuild Loop

**Skaffold** or **Tilt** watch source, rebuild images, load them into kind/k3d, apply manifests, stream logs, port-forward.

```yaml
# skaffold.yaml
apiVersion: skaffold/v4beta11
kind: Config
build:
  artifacts:
    - image: order-api
      context: src/OrderService.Api
      docker: { dockerfile: Dockerfile }
  local: { push: false }
manifests:
  kustomize: { paths: [k8s/overlays/dev] }
portForward:
  - { resourceType: service, resourceName: order-api, namespace: shop, port: 80, localPort: 5000 }
```

```bash
skaffold dev          # watch, rebuild, redeploy, stream logs; Ctrl+C cleans up
```

### Option C: Connect Your Laptop to a Shared Dev Cluster

**mirrord** or **Telepresence** run your local process as if it were inside the cluster: it can call `redis.shop` by name and receive traffic from the cluster. Useful when the system has too many services to run locally.

### .NET Aspire

Aspire orchestrates local dev and can publish deployment artifacts (including for Kubernetes and Azure Container Apps). Treat generated manifests as a starting point and keep reviewed Kustomize/Helm in Git as the source of truth.

### Validate Manifests Before They Reach a Cluster

```bash
kubeconform -strict -summary -kubernetes-version 1.33.0 k8s/rendered/*.yaml   # schema
kube-linter lint k8s/                                                           # best practices
conftest test k8s/ -p policy/                                                   # your own OPA rules
```

---

# Part III: Production Engineering (Advanced)

## 19. Scheduling: Affinity, Taints and Topology Spread

### The Problem

By default the scheduler happily places all three `order-api` replicas on the same node in the same zone. One node reboot or one zone outage takes the whole service down. Conversely, you may want GPU workloads only on GPU nodes and nothing else there.

### How the Scheduler Decides

```
 unscheduled pod
      │
      ▼
 FILTER: drop nodes that can't run it
   - not enough allocatable CPU/memory for requests
   - nodeSelector / required node affinity doesn't match
   - taint not tolerated
   - volume zone mismatch, port conflict, pod (anti-)affinity required rules
      │
      ▼
 SCORE: rank remaining nodes
   - spread, preferred affinity, image already present, balanced utilisation
      │
      ▼
 BIND to the highest-scoring node   (no node fits → Pending, and the cluster autoscaler may add one)
```

### The Tools

| Tool                          | Direction                      | Example                                                   |
| ----------------------------- | ------------------------------ | --------------------------------------------------------- |
| `nodeSelector`                | Pod → node (simple)            | `kubernetes.azure.com/agentpool: apps`                    |
| **Node affinity**             | Pod → node (expressive, required or preferred) | Prefer `Standard_D8s_v5`, require Linux        |
| **Taints + tolerations**      | Node repels pods               | GPU pool tainted `sku=gpu:NoSchedule`; only GPU pods tolerate it |
| **Pod anti-affinity**         | Pod ↔ pod                      | Don't put two `order-api` pods on one node                |
| **Topology spread constraints** | Pod ↔ pod, balanced          | Spread evenly across zones and nodes                      |
| **PriorityClass**             | Pod vs pod                     | Critical pods preempt low-priority ones when full         |

### Node Affinity and Taints

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - { key: kubernetes.azure.com/agentpool, operator: In, values: [apps] }
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 50
          preference:
            matchExpressions:
              - { key: kubernetes.azure.com/scalesetpriority, operator: NotIn, values: [spot] }
  tolerations:
    - key: kubernetes.azure.com/scalesetpriority      # AKS taints spot pools with this
      operator: Equal
      value: spot
      effect: NoSchedule
```

Taint effects: `NoSchedule` (new pods repelled), `PreferNoSchedule` (soft), `NoExecute` (existing pods evicted unless they tolerate it, optionally after `tolerationSeconds`). Kubernetes itself adds `node.kubernetes.io/not-ready` and `unreachable` NoExecute taints; pods tolerate them for 300 seconds by default, which is why a dead node's pods take ~5 minutes to be rescheduled.

```bash
az aks nodepool add -g rg-shop --cluster-name aks-shop -n gpu \
  --node-vm-size Standard_NC6s_v3 --node-taints sku=gpu:NoSchedule --labels workload=gpu
kubectl taint nodes <node> maintenance=true:NoSchedule
kubectl taint nodes <node> maintenance=true:NoSchedule-     # remove
```

Taints keep the wrong pods **off** a node; they don't pull the right pods **onto** it. For dedicated pools you need both a taint and a node affinity/selector.

### Topology Spread Constraints

Better than pod anti-affinity for spreading replicas, because it balances rather than just forbids:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule          # hard: refuse rather than unbalance zones
    labelSelector:
      matchLabels: { app.kubernetes.io/name: order-api }
    matchLabelKeys: [pod-template-hash]       # spread each ReplicaSet independently during rollouts
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway         # soft: prefer different nodes
    labelSelector:
      matchLabels: { app.kubernetes.io/name: order-api }
```

### Priority and Preemption

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: shop-critical }
value: 100000
preemptionPolicy: PreemptLowerPriority
description: "Customer-facing APIs"
```

Pods with `priorityClassName: shop-critical` evict lower-priority pods when the cluster is full. Use sparingly: preempting batch jobs is fine; an arms race of "everything is critical" is not.

### Gotchas

- **`IgnoredDuringExecution`** means affinity rules are checked only at scheduling. Changing node labels doesn't move running pods. The descheduler project can rebalance.
- **Hard zone spread + zonal disks** can deadlock scheduling: the disk pins the pod to zone 1, the spread rule says zone 1 is full. Use ZRS disks or soft constraints for stateful pods.
- **Pod anti-affinity is expensive** at large scale (the scheduler must evaluate every pod). Prefer topology spread.

---

## 20. Autoscaling: HPA, VPA, KEDA and Node Scaling

### Four Layers

```
 ┌────────────────────────────────────────────────────────────────────────────────┐
 │ Pod count     HPA (CPU/memory/custom metrics)  •  KEDA (events: queues, cron)   │
 │ Pod size      VPA (recommends or sets requests)                                 │
 │ Node count    Cluster Autoscaler (scales node pool VMSS)                         │
 │ Node shape    Node Auto Provisioning (Karpenter: picks VM sizes per demand)      │
 └────────────────────────────────────────────────────────────────────────────────┘
```

Pod autoscalers create **pending pods**; node autoscalers react to pending pods by adding nodes, and remove nodes that are underutilised.

### HorizontalPodAutoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: order-api, namespace: shop }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: order-api }
  minReplicas: 3                 # >= number of zones, for availability
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 65 }   # % of REQUEST, not limit
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies: [{ type: Percent, value: 100, periodSeconds: 30 }]   # double at most every 30s
    scaleDown:
      stabilizationWindowSeconds: 300                                # wait 5 min before shrinking
      policies: [{ type: Pods, value: 1, periodSeconds: 60 }]
```

```
 desiredReplicas = ceil( currentReplicas × currentMetric / targetMetric )
 e.g. 4 pods at 90% CPU, target 65%  →  ceil(4 × 90/65) = 6
```

```bash
kubectl get hpa -n shop -w
kubectl describe hpa order-api -n shop      # current metrics, events, why it did (not) scale
```

Requirements: metrics-server (present on AKS), CPU **requests** set on every container, and **no `replicas` in the Deployment manifest**.

CPU is a decent proxy for request-driven .NET APIs. For I/O-bound services, scale on requests per second or latency via custom metrics (Prometheus Adapter or KEDA's Prometheus scaler).

### KEDA: Event-Driven Scaling

KEDA (an AKS add-on) scales on external event sources (Service Bus, Storage Queues, Event Hubs, Kafka, Redis, Prometheus, cron) and can **scale to zero**. It creates and drives an HPA for you.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: notifier, namespace: shop }
spec:
  scaleTargetRef: { name: notifier }
  minReplicaCount: 0
  maxReplicaCount: 20
  cooldownPeriod: 120
  triggers:
    - type: azure-servicebus
      metadata:
        queueName: order-events
        namespace: sb-shop-prod
        messageCount: "50"            # target messages per replica
      authenticationRef:
        name: keda-workload-identity  # TriggerAuthentication using Workload Identity, no connection string
---
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata: { name: keda-workload-identity, namespace: shop }
spec:
  podIdentity: { provider: azure-workload }
```

`ScaledJob` runs one Job per batch of messages, which suits long-running work better than scaling a Deployment that may be scaled down mid-message.

### Vertical Pod Autoscaler

VPA watches actual usage and recommends (or applies) requests and limits. Running it in `Off` / recommendation mode is a low-risk way to right-size:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: { name: order-api, namespace: shop }
spec:
  targetRef: { apiVersion: apps/v1, kind: Deployment, name: order-api }
  updatePolicy: { updateMode: "Off" }     # recommend only
```

```bash
kubectl describe vpa order-api -n shop    # Target / Lower Bound / Upper Bound per container
```

**Don't let VPA and HPA both act on CPU/memory for the same workload**; they fight. VPA on memory + HPA on a custom metric is a workable combination.

### Node Scaling

| Mechanism                         | How it works                                                     |
| --------------------------------- | ---------------------------------------------------------------- |
| **Cluster Autoscaler**            | Per node pool min/max. Adds nodes when pods are Pending for lack of resources; removes nodes whose pods fit elsewhere. |
| **Node Auto Provisioning (NAP)**  | Karpenter-based. Chooses VM sizes on the fly from pending pods' requirements; consolidates underused nodes. No fixed pools for apps. |

```bash
az aks nodepool update -g rg-shop --cluster-name aks-shop -n apps \
  --enable-cluster-autoscaler --min-count 3 --max-count 15
```

### Gotchas

- **Scale-up latency stacks**: HPA sync (15s) + pod start + possibly a new node (2–5 min) + image pull. Keep headroom (lower HPA targets, overprovisioning with low-priority placeholder pods) for spiky traffic.
- **Inflated requests kill scaling efficiency**: a pod requesting 2 CPU and using 0.2 makes HPA utilisation look tiny (never scales) and wastes nodes.
- **Scale-down blocked**: pods with local storage, restrictive PDBs, or `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` keep nodes alive.
- **Scale to zero** means a cold start on the first event. Fine for workers, usually wrong for user-facing APIs.

---

## 21. Availability: PDBs, Zones and Disruptions

### Voluntary vs Involuntary Disruptions

| Involuntary (can't prevent)                 | Voluntary (Kubernetes can coordinate)                   |
| ------------------------------------------- | ------------------------------------------------------- |
| Node hardware/VM failure, kernel panic       | Node drain for upgrades and node image updates          |
| Zone outage                                  | Cluster autoscaler scale-down, NAP consolidation        |
| OOMKill, eviction under node pressure        | Deleting pods, rollouts                                 |
| Spot eviction                                | Moving workloads between pools                          |

You survive involuntary disruptions with **replicas spread across nodes and zones**. You make voluntary ones safe with **PodDisruptionBudgets**.

### PodDisruptionBudget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: order-api, namespace: shop }
spec:
  maxUnavailable: 1                 # or minAvailable: 2
  selector:
    matchLabels: { app.kubernetes.io/name: order-api }
  unhealthyPodEvictionPolicy: AlwaysAllow   # don't let crashing pods block node drains
```

A PDB makes the **Eviction API** refuse an eviction that would violate it. `kubectl drain`, AKS upgrades and the cluster autoscaler all use evictions, so they wait. A plain `kubectl delete pod` ignores PDBs.

### Multi-Zone Design on AKS

```
            Azure region (e.g. West Europe)
  ┌───────────────┬───────────────┬───────────────┐
  │    Zone 1     │    Zone 2     │    Zone 3     │
  │ node node     │ node node     │ node node     │   node pools created with --zones 1 2 3
  │ order-api-a   │ order-api-b   │ order-api-c   │   topology spread across zones
  │ web-a         │ web-b         │               │
  └───────────────┴───────────────┴───────────────┘
       Standard LB / App Gateway for Containers: zone-redundant
       Azure SQL / Redis / Service Bus: zone-redundant SKUs
```

- Node pools spanning zones 1–3.
- `minReplicas` ≥ 3, topology spread on `topology.kubernetes.io/zone`.
- Zone-redundant dependencies (otherwise the cluster survives and the database doesn't).
- Zone-redundant storage (ZRS) for stateful pods, or accept that they're zonal.
- Capacity: losing one of three zones means the other two must absorb 50% more load. Leave headroom or let autoscaling catch up.

For region-level failure: a second cluster in another region, global entry (Azure Front Door / Traffic Manager), and replicated data. That's an architecture decision, not a Kubernetes setting; [section 34](#34-end-to-end-multi-region-aks-behind-azure-traffic-manager) walks through one end to end.

### Gotchas

- **`minAvailable: 100%` or `maxUnavailable: 0`** blocks every drain forever. AKS upgrades then stall or fail.
- **A PDB on a single-replica Deployment** with `minAvailable: 1` is the same thing: the node can never be drained without downtime. Either run 2+ replicas or accept the disruption.
- **PDBs don't protect against rollouts** (that's `maxUnavailable` in the Deployment strategy) or involuntary failures.

---

## 22. Networking Deep Dive: CNI, kube-proxy, NetworkPolicy

### The Kubernetes Network Model

Three rules every implementation must satisfy:

1. Every pod gets its own IP.
2. Pods can reach all other pods without NAT.
3. Agents on a node can reach all pods on that node.

The **CNI plugin** implements this. **Services** add stable virtual IPs on top. **NetworkPolicy** restricts it.

### AKS Networking Options

| Model                              | Pod IPs come from                    | Notes                                                       |
| ---------------------------------- | ------------------------------------ | ----------------------------------------------------------- |
| **Azure CNI Overlay**              | Private overlay CIDR (not the VNet)  | **Default choice.** Conserves VNet IPs; scales to large clusters. Pod egress is SNATed to the node IP. |
| Azure CNI (VNet / pod subnet)      | VNet subnet                          | Pods directly routable from the VNet; consumes many IPs; plan subnets carefully. |
| Kubenet                            | Overlay with route tables            | Legacy; being retired. Don't start new clusters on it.     |
| **Azure CNI powered by Cilium**    | Overlay or VNet                      | eBPF dataplane: replaces kube-proxy, fast NetworkPolicy, L7/FQDN policy, Hubble observability. Recommended dataplane. |
| Bring your own CNI                 | Anything                             | You own it entirely.                                        |

### How a Service Request Actually Flows

```
 notifier pod → order-api.shop:80
   1. DNS: CoreDNS returns ClusterIP 10.0.142.7
   2. Packet leaves pod veth → node network stack
   3. kube-proxy iptables/IPVS rules (or Cilium eBPF) DNAT 10.0.142.7:80 → 10.244.2.5:8080 (random Ready endpoint)
   4. CNI routes to the destination pod (same node: local bridge; other node: overlay / VNet routing)
   5. Reply is reverse-NATed back
```

`externalTrafficPolicy: Local` on LoadBalancer Services preserves client source IP and avoids an extra hop, at the cost of uneven load (only nodes with a local pod get traffic).

### Egress

- By default pods egress via the cluster's outbound type: **Standard Load Balancer SNAT**, **NAT Gateway** (recommended for heavy egress; avoids SNAT port exhaustion), or **user-defined routing** through Azure Firewall for inspection and allow-listing.
- **SNAT port exhaustion** shows up as intermittent connection timeouts to external endpoints under load. Fix with NAT Gateway, connection pooling (`IHttpClientFactory`, not `new HttpClient()` per request) and Private Endpoints for Azure PaaS dependencies.

### NetworkPolicy

By default **every pod can talk to every pod in the cluster**. NetworkPolicy changes that, but only if the dataplane enforces it (Azure Network Policy Manager, Calico or Cilium; choose at cluster creation).

Start with default deny per namespace, then allow explicitly:

```yaml
# 1. Default deny all ingress and egress in shop
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# 2. Allow DNS for everyone (otherwise nothing resolves)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns, namespace: shop }
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
# 3. order-api: accept from the gateway and from web; talk to redis and Azure (443)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: order-api, namespace: shop }
spec:
  podSelector: { matchLabels: { app.kubernetes.io/name: order-api } }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: gateway-infra } }
        - podSelector: { matchLabels: { app.kubernetes.io/name: web } }
      ports: [{ port: 8080 }]
  egress:
    - to: [{ podSelector: { matchLabels: { app.kubernetes.io/name: redis } } }]
      ports: [{ port: 6379 }]
    - to: [{ ipBlock: { cidr: 10.20.0.0/16 } }]     # private endpoints subnet (SQL, Key Vault)
      ports: [{ port: 443 }, { port: 1433 }]
```

Semantics to remember:

- Policies are **additive allow-lists**. Once any policy selects a pod for a direction, everything not allowed is denied.
- Within one `from` item, `namespaceSelector` + `podSelector` together mean AND; separate list items mean OR. This YAML subtlety causes real outages.
- Standard NetworkPolicy is L3/L4 and IP/label based. **FQDN rules** ("allow egress to `*.servicebus.windows.net`") need Cilium (`CiliumNetworkPolicy`) or Azure Firewall.

### Service Mesh

A mesh (Istio, including the AKS Istio add-on, Linkerd, or Cilium's sidecar-less mode) adds mTLS between services, L7 traffic policy, retries, timeouts, and per-request metrics. It also adds operational weight. Adopt it for a concrete need (zero-trust mTLS mandate, cross-service traffic shifting, gRPC load balancing), not by default.

### Gotchas

- **Forgetting DNS egress** in a default-deny namespace: every pod fails with name resolution errors.
- **IP planning with VNet-routable pods**: a /24 pod subnet fills up after a few nodes. Overlay avoids this.
- **NetworkPolicy without an enforcing dataplane** is silently ignored.
- **Pod CIDR / Service CIDR overlapping on-prem or peered ranges** breaks hybrid connectivity and can't be changed after creation.

---

## 23. Security: RBAC, ServiceAccounts and Pod Security

### Threat Model

```
  ┌──────────────── who can reach the API server? (private cluster, authorised IPs)
  │   ┌──────────── who are they? (Entra ID authN, no local accounts)
  │   │   ┌──────── what may they do? (RBAC)
  │   │   │   ┌──── what may their pods do? (Pod Security, admission policy)
  │   │   │   │   ┌─ what can a compromised pod reach? (NetworkPolicy, identity scope, node hardening)
  ▼   ▼   ▼   ▼   ▼
```

### Authentication on AKS

- **Entra ID integration with Azure RBAC for Kubernetes**, and **local accounts disabled** (`--disable-local-accounts`). Otherwise `az aks get-credentials --admin` gives anyone with that Azure permission a cluster-admin certificate that can't be revoked per user.
- Humans authenticate via `kubelogin`; pipelines via workload identity federation or a service principal.
- **Private cluster** or API server authorised IP ranges / VNet integration so the API isn't on the open internet.

### RBAC

```
 Role / ClusterRole       = set of verbs on resources       (what)
 RoleBinding / ClusterRoleBinding = grants it to subjects   (who, where)
 subjects: User, Group (Entra ID group object ID), ServiceAccount
```

```yaml
# Read-only for the orders team in shop, plus pod exec and port-forward for debugging
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: orders-developer, namespace: shop }
rules:
  - apiGroups: ["", apps, batch, autoscaling, networking.k8s.io, gateway.networking.k8s.io]
    resources: [pods, pods/log, services, endpoints, configmaps, deployments, replicasets,
                jobs, cronjobs, horizontalpodautoscalers, ingresses, httproutes, events]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [pods/exec, pods/portforward]
    verbs: [create]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: orders-developer, namespace: shop }
subjects:
  - kind: Group
    name: 7c1f5e2a-....-....-....-............     # Entra ID group object ID
    apiGroup: rbac.authorization.k8s.io
roleRef: { kind: Role, name: orders-developer, apiGroup: rbac.authorization.k8s.io }
```

```bash
kubectl auth can-i create deployments -n shop
kubectl auth can-i --list -n shop --as=system:serviceaccount:shop:order-api
```

Built-in ClusterRoles: `view`, `edit`, `admin` (namespace-scoped when bound with a RoleBinding), `cluster-admin`.

Privilege-escalation verbs to guard: `secrets` get/list, `pods/exec`, `create pods` (can mount any Secret and ServiceAccount in the namespace), `escalate`, `bind`, `impersonate`, and anything on `nodes/proxy`.

### ServiceAccounts

Every pod runs as a ServiceAccount (`default` if unspecified). Kubernetes projects a **short-lived, audience-bound token** into the pod, which the app can use to call the API server and which Workload Identity exchanges for Entra ID tokens.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-api
  namespace: shop
automountServiceAccountToken: false     # app doesn't call the Kubernetes API
```

- One ServiceAccount per workload, never share `default`.
- Disable token automount unless needed (Workload Identity projects its own token anyway).
- Grant ServiceAccounts RBAC only if the app genuinely calls the Kubernetes API (operators, controllers).

### Pod Security Standards

Pod Security Admission enforces three built-in levels per namespace:

| Level          | Blocks                                                                     |
| -------------- | -------------------------------------------------------------------------- |
| `privileged`   | Nothing                                                                    |
| `baseline`     | Privileged containers, host namespaces, hostPath, host ports, dangerous capabilities |
| **`restricted`** | Above + requires non-root, drop ALL capabilities, no privilege escalation, seccomp RuntimeDefault |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

The `securityContext` in [section 7](#7-deployments-and-replicasets) is what a `restricted`-compliant pod looks like, and maps directly from the Docker hardening flags:

| Docker flag                                 | securityContext                                   |
| ------------------------------------------- | ------------------------------------------------- |
| `--user 1654`                               | `runAsUser: 1654`, `runAsNonRoot: true`           |
| `--read-only`                               | `readOnlyRootFilesystem: true`                    |
| `--cap-drop=ALL`                            | `capabilities: { drop: ["ALL"] }`                 |
| `--security-opt no-new-privileges`          | `allowPrivilegeEscalation: false`                 |
| default seccomp                             | `seccompProfile: { type: RuntimeDefault }`        |
| `--tmpfs /tmp`                              | `emptyDir` mounted at `/tmp`                      |

### Node and Cluster Hardening

- Keep node images current (auto-upgrade channel `NodeImage` or `SecurityPatch`, [section 31](#31-upgrades-and-day-2-operations)).
- Azure Linux or Ubuntu node OS; consider confidential or trusted-launch VMs for sensitive workloads.
- Microsoft Defender for Containers: runtime threat detection, vulnerability assessment, posture.
- Audit logs: enable `kube-audit-admin` diagnostic logs to Log Analytics.
- **Never** grant pods `hostNetwork`, `hostPID`, `privileged`, or `hostPath` mounts of `/`, `/var/run`, `/etc/kubernetes`. A privileged pod is root on the node, and a node's kubelet credentials are a stepping stone to the cluster.

### Gotchas

- **`create pod` in a namespace ≈ read every Secret in it.** RBAC on Secrets alone doesn't protect them.
- **ClusterRoleBinding to `cluster-admin` for a CI pipeline** is the most common real-world over-privilege. Scope CI to the namespaces it deploys.
- **`default` ServiceAccount with RBAC grants** gives those permissions to every pod in the namespace that forgot to set a ServiceAccount.

---

## 24. Identity and Secrets on Azure

### The Problem

On App Service, Managed Identity gives your app Entra ID tokens with no secret anywhere. On a shared AKS node, many pods share one VM, so the VM's identity can't be "the app's identity." You need per-workload identity.

### Workload Identity

Kubernetes issues a signed ServiceAccount token. Entra ID trusts the cluster's **OIDC issuer** via a **federated identity credential** on a user-assigned managed identity. The pod exchanges its Kubernetes token for an Entra ID token.

```
  pod (SA shop/order-api) ──projected SA token──▶ Azure.Identity (WorkloadIdentityCredential)
                                                          │ token exchange
                                                          ▼
                                              Entra ID: "issuer = aks-shop OIDC,
                                                         subject = system:serviceaccount:shop:order-api"
                                                         matches federated credential on id-order-api
                                                          │
                                                          ▼
                                              access token for Azure SQL / Service Bus / Key Vault
```

Setup:

```bash
az aks update -g rg-shop -n aks-shop --enable-oidc-issuer --enable-workload-identity
ISSUER=$(az aks show -g rg-shop -n aks-shop --query oidcIssuerProfile.issuerUrl -o tsv)

az identity create -g rg-shop -n id-order-api
CLIENT_ID=$(az identity show -g rg-shop -n id-order-api --query clientId -o tsv)

az identity federated-credential create -g rg-shop --identity-name id-order-api \
  --name aks-shop-order-api --issuer "$ISSUER" \
  --subject system:serviceaccount:shop:order-api --audiences api://AzureADTokenExchange

# grant data-plane roles to the identity, e.g. Service Bus Data Sender, Key Vault Secrets User
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-api
  namespace: shop
  annotations:
    azure.workload.identity/client-id: "<CLIENT_ID>"
---
# in the Deployment pod template
metadata:
  labels:
    azure.workload.identity/use: "true"     # webhook injects AZURE_CLIENT_ID, AZURE_TENANT_ID,
                                            # AZURE_FEDERATED_TOKEN_FILE and the token volume
spec:
  serviceAccountName: order-api
```

Application code doesn't change from App Service:

```csharp
var credential = new DefaultAzureCredential();   // picks up WorkloadIdentityCredential in AKS
builder.Services.AddAzureClients(c =>
{
    c.AddServiceBusClientWithNamespace("sb-shop-prod.servicebus.windows.net");
    c.UseCredential(credential);
});
// Azure SQL: "Authentication=Active Directory Workload Identity" in the connection string
// (or Active Directory Default with Microsoft.Data.SqlClient 5.x+)
```

```ts
import { DefaultAzureCredential } from "@azure/identity";
import { ServiceBusClient } from "@azure/service-bus";
const sb = new ServiceBusClient("sb-shop-prod.servicebus.windows.net", new DefaultAzureCredential());
```

### Key Vault via the Secrets Store CSI Driver

For secrets that truly must exist (third-party API keys, certificates), mount them from Key Vault:

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata: { name: order-api-kv, namespace: shop }
spec:
  provider: azure
  parameters:
    clientID: "<CLIENT_ID>"                 # workload identity
    keyvaultName: kv-shop-prod
    tenantId: "<TENANT_ID>"
    objects: |
      array:
        - |
          objectName: payment-provider-api-key
          objectType: secret
  secretObjects:                            # optional: also sync into a k8s Secret for env vars
    - secretName: order-api-kv
      type: Opaque
      data:
        - { objectName: payment-provider-api-key, key: Payments__ApiKey }
```

```yaml
volumes:
  - name: kv
    csi:
      driver: secrets-store.csi.k8s.io
      readOnly: true
      volumeAttributes: { secretProviderClass: order-api-kv }
containers:
  - name: order-api
    volumeMounts: [{ name: kv, mountPath: /mnt/secrets, readOnly: true }]
```

```csharp
// read mounted files as configuration: /mnt/secrets/payment-provider-api-key
builder.Configuration.AddKeyPerFile("/mnt/secrets", optional: true, reloadOnChange: true);
```

Alternatives: **External Secrets Operator** (syncs Key Vault into Kubernetes Secrets without a volume mount), or reading Key Vault directly from code with `AddAzureKeyVault` + Workload Identity.

### Pulling From ACR

```bash
az aks update -g rg-shop -n aks-shop --attach-acr contoso
```

This grants the kubelet identity `AcrPull`. No `imagePullSecrets` required. Combine with ACR private endpoints and disabled public access in production.

### Gotchas

- **Federated credential subject must match exactly**: `system:serviceaccount:<namespace>:<name>`. Renaming the namespace or ServiceAccount breaks auth with `AADSTS70021`.
- **Missing the pod label** `azure.workload.identity/use: "true"` means no env vars and no token; `DefaultAzureCredential` then falls through to other credentials and fails confusingly.
- **Token caching**: credentials refresh tokens automatically; don't cache access tokens yourself beyond their lifetime.
- **Secrets synced to Kubernetes Secrets** lose some of the benefit; prefer file mounts or direct SDK access.

---

## 25. Policy and Admission Control

### Admission in the Request Path

```
 request → authN → authZ (RBAC) → MUTATING admission → schema validation → VALIDATING admission → etcd
                                   (inject sidecars,                        (Pod Security, Azure Policy,
                                    default labels,                          ValidatingAdmissionPolicy,
                                    Workload Identity env)                   Kyverno/Gatekeeper)
```

RBAC answers "may this user create a Deployment?" Admission answers "may **this particular** Deployment exist?"

### Options

| Tool                                     | Language        | Notes                                                       |
| ---------------------------------------- | --------------- | ----------------------------------------------------------- |
| **Pod Security Admission**               | Built-in levels | Covers pod hardening only                                   |
| **ValidatingAdmissionPolicy**            | CEL, in-process | Built-in, no webhook to operate; great for simple rules     |
| **Azure Policy for AKS** (Gatekeeper)    | Rego, managed   | Built-in initiatives, compliance reporting in Azure Policy  |
| **Kyverno**                              | YAML            | Validate, mutate, generate, verify image signatures         |
| **OPA Gatekeeper** (self-managed)        | Rego            | Flexible, steeper learning curve                            |

### ValidatingAdmissionPolicy Example

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: { name: images-from-acr-by-digest }
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [apps]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [deployments, statefulsets, daemonsets]
  validations:
    - expression: >-
        object.spec.template.spec.containers.all(c,
          c.image.startsWith('contoso.azurecr.io/') && c.image.contains('@sha256:'))
      message: "Images must come from contoso.azurecr.io and be pinned by digest."
    - expression: >-
        object.spec.template.spec.containers.all(c,
          has(c.resources.requests) && has(c.resources.limits) && has(c.resources.limits.memory))
      message: "Every container needs requests and a memory limit."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: { name: images-from-acr-by-digest }
spec:
  policyName: images-from-acr-by-digest
  validationActions: [Deny]            # start with [Audit, Warn], then Deny
  matchResources:
    namespaceSelector:
      matchLabels: { policy.contoso.com/enforce: "true" }
```

### Policies Worth Having Everywhere

- Images only from your registry; no `:latest`; ideally digest-pinned and **signature-verified** (Ratify / Kyverno `verifyImages` / AKS Image Integrity).
- Pod Security `restricted` (exceptions per namespace for system agents).
- Required labels: owner, app name, cost centre.
- Requests and memory limits required.
- No `LoadBalancer` Services with public IPs outside the ingress namespace.
- No `hostPath`, `hostNetwork`, privileged pods.
- Probes required on Deployments.

### Gotchas

- **Webhook availability is cluster availability.** A down admission webhook with `failurePolicy: Fail` blocks every matching create/update, including your fix. Exclude `kube-system` and run webhooks highly available.
- **Roll out in Audit mode first.** Turning on Deny over existing workloads breaks the next deploy of everything non-compliant.
- **Mutation surprises.** Mutating webhooks change what's stored versus what's in Git; GitOps tools then show permanent drift unless configured to ignore those fields.

---

## 26. Observability: Logs, Metrics, Traces

### The Rules (Unchanged From Docker)

Logs as structured JSON to stdout, metrics and traces via OpenTelemetry, configuration via env vars. Kubernetes adds **where** that telemetry goes and lots of **context** (pod, namespace, node, deployment).

### Logs

```bash
kubectl logs deploy/order-api -n shop --since=15m              # one pod of the deployment
kubectl logs -l app.kubernetes.io/name=order-api -n shop --prefix --max-log-requests 10
kubectl logs <pod> -n shop --previous                          # last crashed instance: first thing to check
stern order-api -n shop                                        # tail all matching pods, colourised
```

Container logs are files on the node (`/var/log/pods`), rotated by the kubelet. They disappear with the pod. Production needs a collector shipping them off the node:

- **Container Insights** (Azure Monitor agent DaemonSet) → Log Analytics. Use `ContainerLogV2` schema and filter noisy namespaces to control cost.
- Alternatives: OpenTelemetry Collector, Fluent Bit → Loki / Elastic / Splunk.

```kusto
ContainerLogV2
| where PodNamespace == "shop" and ContainerName == "order-api"
| where LogLevel in ("error", "critical") or LogMessage has "Exception"
| project TimeGenerated, PodName, LogMessage
| order by TimeGenerated desc
```

### Metrics

| Layer                  | Source                                       | Examples                                               |
| ---------------------- | -------------------------------------------- | ------------------------------------------------------ |
| Node                   | node-exporter / kubelet                       | CPU, memory, disk pressure                             |
| Container              | cAdvisor (kubelet)                            | `container_cpu_cfs_throttled_periods_total`, `container_memory_working_set_bytes` |
| Kubernetes objects     | kube-state-metrics                            | Desired vs available replicas, pod phase, restarts, HPA state |
| Application            | OpenTelemetry / Prometheus endpoint           | Request rate, errors, duration (RED), queue depth      |

On AKS: **Azure Monitor managed service for Prometheus** + **Azure Managed Grafana**, with prebuilt dashboards and recording rules. Self-hosted: kube-prometheus-stack.

Alerts worth having on day one:

- Pod restarts / CrashLoopBackOff, OOMKilled containers
- Deployment available replicas < desired for > 10 min
- CPU throttling ratio > 25% for latency-sensitive services
- Node NotReady, node disk/memory pressure
- PVC usage > 80%
- HPA at `maxReplicas` for a sustained period
- Certificate expiry, Job failures, CronJob not run

### Traces

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: http://otel-collector.monitoring:4317
  - name: OTEL_RESOURCE_ATTRIBUTES
    value: k8s.namespace.name=shop,k8s.deployment.name=order-api,service.version=1.4.2
  - name: OTEL_SERVICE_NAME
    value: order-api
```

An OpenTelemetry Collector (as a DaemonSet or gateway Deployment) enriches spans with Kubernetes metadata (`k8sattributes` processor) and exports to Application Insights (Azure Monitor exporter), Jaeger, Tempo or a vendor. Application Insights auto-instrumentation for AKS can also inject the SDK without code changes for supported languages.

### Events

Kubernetes events (scheduling failures, probe failures, image pulls, OOMKills) are gold for debugging but are retained only ~1 hour. Ship them (Container Insights collects them; or an event exporter).

```bash
kubectl get events -n shop --sort-by=.lastTimestamp
kubectl get events -A --field-selector type=Warning
kubectl events --for deployment/order-api -n shop
```

---

## 27. GitOps and CI/CD

### Push vs Pull

```
 PUSH (CI deploys)                                  PULL (GitOps)
 ┌────────┐ build/test/push ┌─────┐                 ┌────────┐ build/test/push ┌─────┐
 │  CI    │────────────────▶│ ACR │                 │  CI    │────────────────▶│ ACR │
 │        │ kubectl/helm    └─────┘                 │        │ commit digest   └─────┘
 │        │────────────────▶ cluster                │        │──────────▶ config repo
 └────────┘ (CI needs cluster creds)                └────────┘                 │
                                                       cluster: Flux / Argo CD │ pulls & reconciles
                                                                               ▼
                                                                    (no inbound creds; drift is reverted)
```

| Aspect                      | Push (pipeline runs `helm upgrade`)     | Pull (GitOps: Flux, Argo CD)                    |
| --------------------------- | --------------------------------------- | ----------------------------------------------- |
| Cluster credentials         | In CI                                   | Only in-cluster agent                           |
| Drift detection             | None                                    | Continuous; auto-heal                           |
| Audit trail                 | Pipeline logs                           | Git history = deployment history                |
| Multi-cluster               | One pipeline step per cluster           | Each cluster pulls its own config               |
| Rollback                    | Rerun old pipeline / `helm rollback`    | `git revert`                                    |
| Simplicity for small teams  | **Simpler**                             | One more system to run                          |

On AKS, Flux is available as the managed **GitOps extension**; Argo CD is the popular alternative with a strong UI.

### Repository Layout (GitOps)

```
platform-config/
├── clusters/
│   ├── aks-shop-dev/           # what's installed on each cluster
│   │   └── kustomization.yaml  # → infrastructure + apps for dev
│   └── aks-shop-prod/
├── infrastructure/             # cert-manager, KEDA, policies, gateway (platform team)
└── apps/
    └── order-api/
        ├── base/
        └── overlays/{dev,test,prod}/
```

### Pipeline Shape

```
 PR:    build → unit tests → image build → scan → render manifests → kubeconform + policy (conftest)
 main:  build once → push by digest → sign → SBOM
        → update dev overlay digest (commit)        ── Flux/Argo deploys to dev
        → smoke tests against dev
        → PR to promote same digest to test / prod  ── approval = merge
 prod:  progressive rollout (section 28), automatic rollback on SLO breach
```

### GitHub Actions (Push Model) to AKS With OIDC

```yaml
name: deploy-order-api
on:
  push: { branches: [main] }
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod                 # protection rules / approvals
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/use-kubelogin@v1
        with: { kubelogin-version: v0.1.6 }
      - uses: azure/aks-set-context@v4
        with: { resource-group: rg-shop, cluster-name: aks-shop, use-kubelogin: "true" }
      - name: Migrate database
        run: |
          kubectl apply -f k8s/jobs/migrate.yaml
          kubectl wait --for=condition=complete job/order-db-migrate-${{ github.sha }} -n shop --timeout=10m
      - name: Deploy
        run: |
          cd k8s/overlays/prod
          kustomize edit set image contoso.azurecr.io/order-api@${{ needs.build.outputs.digest }}
          kubectl apply -k . --server-side --field-manager=github-actions
          kubectl rollout status deploy/order-api -n shop --timeout=10m
```

The CI identity should have Azure RBAC "Azure Kubernetes Service RBAC Writer" scoped to the `shop` namespace, not cluster admin.

### Gotchas

- **Rebuilding per environment** breaks "the image you tested is the image you deployed." Promote digests.
- **GitOps + HPA**: exclude `spec.replicas` from diff (Argo CD `ignoreDifferences`), or simply omit it.
- **Secrets in the config repo**: never in plain form; use Key Vault references, SOPS, or Sealed Secrets.
- **Ordering across apps** (CRDs before CRs, namespace before resources, migrations before app): Flux `dependsOn`, Argo CD sync waves.

---

## 28. Progressive Delivery: Blue-Green and Canary

### Strategies

| Strategy                 | How                                                          | Rollback                  | Cost                     |
| ------------------------ | ------------------------------------------------------------ | ------------------------- | ------------------------ |
| **Rolling update**       | Replace pods gradually (built-in)                            | Another rollout (minutes) | No extra capacity        |
| **Blue-green**           | Run v2 fully alongside v1; switch Service selector / route   | Switch back (seconds)     | 2× capacity during switch |
| **Canary**               | Send 5% → 25% → 100% of traffic to v2, watch metrics         | Shift traffic back        | Small extra capacity     |
| **Feature flags**        | Deploy dark, enable per user/tenant in app (Azure App Configuration) | Toggle off           | Code complexity          |

### Blue-Green With Plain Kubernetes

```yaml
# Two Deployments: order-api-blue (v1.4.1) and order-api-green (v1.4.2), labelled track=blue/green
apiVersion: v1
kind: Service
metadata: { name: order-api, namespace: shop }
spec:
  selector:
    app.kubernetes.io/name: order-api
    track: green                     # flip blue ↔ green to switch all traffic
  ports: [{ port: 80, targetPort: http }]
```

### Canary With Gateway API Weights

The HTTPRoute in [section 13](#13-ingress-and-gateway-api) already splits 90/10 between two Services. Manual canaries are fine to learn; automate them in production.

### Argo Rollouts / Flagger

These replace the Deployment's rollout logic with steps and **automated analysis**:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: order-api, namespace: shop }
spec:
  # selector and template exactly as in the Deployment
  strategy:
    canary:
      canaryService: order-api-canary
      stableService: order-api
      trafficRouting:
        plugins:
          argoproj-labs/gatewayAPI: { httpRoute: shop, namespace: shop }
      steps:
        - setWeight: 5
        - analysis: { templates: [{ templateName: error-rate }] }
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 50
        - analysis: { templates: [{ templateName: error-rate }] }
        # then 100%
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: error-rate, namespace: shop }
spec:
  metrics:
    - name: error-rate
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.01        # < 1% 5xx
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_server_request_duration_seconds_count{service="order-api-canary",http_response_status_code=~"5.."}[2m]))
            / sum(rate(http_server_request_duration_seconds_count{service="order-api-canary"}[2m]))
```

If analysis fails, traffic snaps back to stable and the rollout is aborted, without a human.

### Gotchas

- **Canary needs enough traffic** to be statistically meaningful. At 5% of 10 rps, one error is a 2% error rate.
- **Sticky sessions and caches** blur results; prefer header-based routing for internal testers first.
- **Database changes still apply to everyone.** Canaries de-risk code, not schema. Expand/contract migrations remain mandatory.

---

## 29. Troubleshooting Playbook

### First Five Commands

```bash
kubectl get pods -n shop -o wide                         # status, restarts, node
kubectl describe pod <pod> -n shop                       # events at the bottom: read them
kubectl logs <pod> -n shop --previous                    # why did the last instance die?
kubectl get events -n shop --sort-by=.lastTimestamp | tail -30
kubectl get deploy,rs,svc,endpointslices,hpa -n shop
```

### Symptom → Cause → Fix

| Symptom                                   | Likely cause                                              | Fix                                                        |
| ----------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------- |
| `Pending`, event `Insufficient cpu/memory` | Requests too large / no capacity                          | Lower requests, add nodes, check autoscaler logs           |
| `Pending`, `didn't match node affinity/selector` or `untolerated taint` | Scheduling rules exclude all nodes | Fix labels/tolerations; check pool labels               |
| `Pending`, `volume node affinity conflict` | Zonal disk in a zone without capacity                    | ZRS disk, nodes in that zone, `WaitForFirstConsumer`        |
| `Pending`, PVC `Pending`                  | StorageClass missing / quota / CSI error                  | `kubectl describe pvc`                                     |
| `ImagePullBackOff`                        | Wrong tag/digest, ACR not attached, private endpoint DNS | `describe pod`; `az aks check-acr -g rg -n aks --acr contoso.azurecr.io` |
| `CrashLoopBackOff`, exit 1                | App startup exception (config, connection string)         | `logs --previous`                                          |
| `CrashLoopBackOff`, exit 137, OOMKilled   | Memory limit too low / leak                               | Raise limit; profile; GC settings                          |
| Restarts, event "Liveness probe failed"   | Liveness too aggressive, slow start, dependency in liveness | Add startup probe; fix liveness to process-only          |
| `CreateContainerConfigError`              | Missing ConfigMap/Secret/key                              | Create it or mark `optional`                               |
| Running but 0/1 Ready                     | Readiness failing                                         | `describe` for probe output; check dependency              |
| Service times out / connection refused    | Selector mismatch, no Ready endpoints, wrong `targetPort`, NetworkPolicy | `get endpointslices`; test from a debug pod  |
| 502/503 at ingress during deploys         | Termination race                                          | preStop sleep, readiness, `maxUnavailable: 0`              |
| Intermittent timeouts to external services | SNAT exhaustion, DNS `ndots` storms, CoreDNS throttling  | NAT Gateway, connection pooling, FQDN with trailing dot    |
| High latency, CPU far from limit          | CPU throttling (CFS quota)                                | Remove/raise CPU limit; check throttling metric            |
| Rollout stuck                             | New pods never Ready, PDB, quota exceeded                 | `rollout status`, `describe rs`, `describe quota`          |
| Node `NotReady`                           | Kubelet/VM issue, disk pressure                           | `describe node`; AKS node auto-repair; cordon and drain    |
| Namespace stuck `Terminating`             | Finalizer on a leftover resource                          | Find the resource; fix or remove its controller            |
| `Forbidden` from kubectl                  | RBAC / wrong context                                      | `kubectl auth can-i ...`, `kubectl config current-context` |

### Debugging Inside the Cluster

```bash
# Throwaway toolbox pod in the namespace
kubectl run netshoot --rm -it -n shop --image=nicolaka/netshoot -- bash
#   curl -v http://order-api.shop/health/ready ; dig order-api.shop.svc.cluster.local ; nc -zv redis 6379

# Ephemeral debug container attached to a running (chiseled) pod, sharing its process namespace
kubectl debug -it <pod> -n shop --image=nicolaka/netshoot --target=order-api

# Copy of a crashing pod with the command replaced, so you can poke around
kubectl debug <pod> -n shop -it --copy-to=order-api-debug --container=order-api -- sh

# Node-level shell (host filesystem at /host)
kubectl debug node/<node> -it --image=mcr.microsoft.com/cbl-mariner/busybox:2.0

# Bypass ingress and Service: talk straight to a pod
kubectl port-forward pod/<pod> 8080:8080 -n shop
```

.NET diagnostics in a running pod: attach an ephemeral container with the `dotnet-*` tools (`dotnet-counters`, `dotnet-trace`, `dotnet-dump`) sharing the process namespace, then `kubectl cp` dumps out. Set `DOTNET_DbgEnableMiniDump=1` and write dumps to a mounted volume to capture crashes.

### AKS-Specific Help

```bash
az aks show -g rg-shop -n aks-shop --query "{k8s:kubernetesVersion, state:provisioningState, power:powerState.code}"
az aks nodepool list -g rg-shop --cluster-name aks-shop -o table
az aks check-acr -g rg-shop -n aks-shop --acr contoso.azurecr.io
```

The Azure portal's **Diagnose and solve problems** blade for AKS runs automated checks (networking, node health, upgrade failures, SNAT) and is worth trying early.

---

# Part IV: AKS and Platform Engineering (Expert)

## 30. AKS Cluster Design

### Do You Need AKS at All?

| Requirement                                                         | Container Apps | AKS |
| ------------------------------------------------------------------- | :------------: | :-: |
| Run HTTP microservices and event-driven workers                     | ✅             | ✅  |
| Scale to zero, KEDA, Dapr, revisions with traffic split             | ✅ (built in)  | ✅ (you install/configure) |
| No cluster upgrades or node management                              | ✅             | ❌ (AKS Automatic reduces it) |
| DaemonSets, custom operators/CRDs, privileged node agents           | ❌             | ✅  |
| Fine-grained network policy, service mesh choice, custom CNI         | Limited        | ✅  |
| Many teams on one shared platform with their own namespaces         | Limited        | ✅  |
| GPU pools, Windows nodes, specialised VM sizes                      | Partial        | ✅  |

If most rows you need are in the first three, start with Container Apps. Everything in this handbook about probes, resources, identity and the container contract still applies.

### AKS Automatic vs Standard

- **AKS Automatic**: opinionated, production-ready defaults: Node Auto Provisioning, Azure CNI Overlay with Cilium, Workload Identity, managed Prometheus, deployment safeguards, automatic upgrades. Good default for teams that want Kubernetes APIs without assembling the platform.
- **AKS Standard**: everything configurable. Choose when you need control over node pools, networking or add-ons that Automatic fixes.

### Key Decisions (Many Are Permanent)

| Decision                    | Recommendation                                             | Changeable later?                  |
| --------------------------- | ---------------------------------------------------------- | ---------------------------------- |
| Cluster tier                | Standard (uptime SLA) for prod                             | Yes                                |
| Network model               | Azure CNI Overlay + Cilium dataplane                       | Limited; plan up front             |
| Pod / Service CIDRs         | Non-overlapping with VNets and on-prem                     | **No**                             |
| API server access           | Private cluster or VNet integration + authorised IPs       | Partially                          |
| Identity                    | Entra ID + Azure RBAC, local accounts disabled, Workload Identity | Yes                        |
| Outbound                    | NAT Gateway or UDR via Azure Firewall                      | Possible, disruptive               |
| Zones                       | Node pools across 3 zones                                  | Per pool at creation               |
| Node pools                  | Small system pool (tainted `CriticalAddonsOnly`) + user pools by workload type | Add/remove pools anytime |
| Node OS                     | Azure Linux or Ubuntu; ephemeral OS disks                  | Per pool                           |
| Upgrade channels            | Auto-upgrade `patch` + node OS `SecurityPatch`/`NodeImage`, with maintenance windows | Yes |
| Ingress                     | Application Gateway for Containers or app routing add-on   | Yes, with migration effort         |
| Monitoring                  | Container Insights + Managed Prometheus/Grafana            | Yes                                |
| Policy                      | Azure Policy add-on, Pod Security restricted baseline      | Yes                                |

### Creating a Cluster (Bicep Excerpt)

Clusters should be created from IaC (Bicep/Terraform), never by hand.

```bicep
resource aks 'Microsoft.ContainerService/managedClusters@2024-09-01' = {
  name: 'aks-shop-prod'
  location: location
  sku: { name: 'Base', tier: 'Standard' }
  identity: { type: 'UserAssigned', userAssignedIdentities: { '${controlPlaneIdentity.id}': {} } }
  properties: {
    kubernetesVersion: '1.33'
    dnsPrefix: 'aks-shop-prod'
    disableLocalAccounts: true
    aadProfile: { managed: true, enableAzureRBAC: true }
    oidcIssuerProfile: { enabled: true }
    securityProfile: { workloadIdentity: { enabled: true } }
    networkProfile: {
      networkPlugin: 'azure'
      networkPluginMode: 'overlay'
      networkDataplane: 'cilium'
      networkPolicy: 'cilium'
      podCidr: '10.244.0.0/16'
      serviceCidr: '10.0.0.0/16'
      dnsServiceIP: '10.0.0.10'
      outboundType: 'userAssignedNATGateway'
    }
    apiServerAccessProfile: { enablePrivateCluster: true }
    autoUpgradeProfile: { upgradeChannel: 'patch', nodeOSUpgradeChannel: 'NodeImage' }
    agentPoolProfiles: [
      {
        name: 'system'
        mode: 'System'
        vmSize: 'Standard_D4ds_v5'
        count: 3
        availabilityZones: [ '1', '2', '3' ]
        osDiskType: 'Ephemeral'
        nodeTaints: [ 'CriticalAddonsOnly=true:NoSchedule' ]
        vnetSubnetID: nodeSubnet.id
      }
      {
        name: 'apps'
        mode: 'User'
        vmSize: 'Standard_D8ds_v5'
        enableAutoScaling: true
        minCount: 3
        maxCount: 15
        availabilityZones: [ '1', '2', '3' ]
        osDiskType: 'Ephemeral'
        vnetSubnetID: nodeSubnet.id
      }
    ]
    addonProfiles: {
      azurepolicy: { enabled: true }
      azureKeyvaultSecretsProvider: { enabled: true, config: { enableSecretRotation: 'true' } }
    }
    workloadAutoScalerProfile: { keda: { enabled: true } }
  }
}
```

### How Many Clusters?

| Pattern                                | Pros                                       | Cons                                        |
| -------------------------------------- | ------------------------------------------ | ------------------------------------------- |
| One cluster per environment (dev/test/prod) | Clear blast radius; prod isolated     | More clusters to operate                    |
| One cluster per team/app               | Strong isolation                           | Cost, sprawl, inconsistent operations       |
| Shared multi-tenant clusters per env   | Efficient, consistent platform             | Needs strong tenancy controls ([section 33](#33-multi-tenancy-and-platform-engineering)) |
| Clusters per region (prod)             | Regional resilience                        | Data replication and traffic management     |

A common starting point: **non-prod cluster (namespaces per env) + one prod cluster per region**, with everything defined in IaC and GitOps so a cluster is replaceable.

### Cost Levers

- Right-size requests (VPA recommendations, AKS cost analysis add-on, OpenCost).
- Cluster autoscaler / NAP consolidation; scale non-prod to zero at night (`az aks stop` or pool scale-down).
- **Spot node pools** for interruptible batch work (taint + toleration).
- Reserved instances / savings plans for the steady baseline.
- Arm64 (Ampere/Cobalt) node pools for multi-arch images ([Docker handbook section 22](../docker/docker-handbook.md#22-multi-architecture-images)).
- Log ingestion filtering; Basic/Auxiliary logs tiers for verbose data.

---

## 31. Upgrades and Day-2 Operations

### The Version Treadmill

Kubernetes releases about three minor versions per year, and each is supported for roughly a year upstream. AKS supports a window of recent minors (plus optional Long-Term Support on Premium tier). If you don't upgrade, you fall out of support and lose security patches. **Plan for a minor upgrade every few months.**

### What Gets Upgraded

| Layer                           | How                                              | Disruption                               |
| ------------------------------- | ------------------------------------------------ | ---------------------------------------- |
| Control plane (Kubernetes minor/patch) | `az aks upgrade --control-plane-only` or auto-upgrade | None for workloads             |
| Node pools (Kubernetes version) | Surge upgrade: new nodes added, old cordoned and drained | Pods evicted (PDB-respecting)     |
| Node OS image (security patches) | Node image upgrade / `NodeImage` channel         | Same drain process                        |
| Add-ons (CoreDNS, CSI, KEDA...) | Managed by AKS with the version                  | Usually none                             |
| Your Helm-installed tools       | You                                              | Depends                                   |

### Surge Upgrade Mechanics

```
 for each batch (maxSurge, e.g. 33%):
   1. add surge nodes with new version
   2. cordon old node (no new pods)
   3. drain old node: evict pods respecting PDBs (waits, up to drain timeout)
   4. delete old node
```

```bash
az aks get-upgrades -g rg-shop -n aks-shop -o table
az aks nodepool update -g rg-shop --cluster-name aks-shop -n apps --max-surge 33%
az aks upgrade -g rg-shop -n aks-shop --kubernetes-version 1.34.1 --control-plane-only
az aks nodepool upgrade -g rg-shop --cluster-name aks-shop -n apps --kubernetes-version 1.34.1
```

### Before Every Minor Upgrade

1. Read the Kubernetes and AKS release notes for **removed APIs** and behaviour changes.
2. Scan manifests and Helm releases for deprecated APIs (`kubent`, `pluto`, AKS's API deprecation detection which can block upgrades that would break you).
3. Upgrade non-prod first; run smoke tests.
4. Check PDBs aren't blocking (`maxUnavailable: 0`, single replicas).
5. Confirm surge capacity: subnet IPs (VNet CNI), quota for extra VMs.
6. Upgrade third-party controllers to versions that support the new minor.
7. Schedule maintenance windows (`az aks maintenanceconfiguration`).

### Blue-Green Clusters

For major changes (network model, big version jumps, risky add-on changes), build a new cluster from IaC, deploy via GitOps, shift traffic at the global layer (Front Door / DNS), then retire the old one. This only works if clusters are cattle: no hand-made state, data outside the cluster.

### Day-2 Routine

| Cadence    | Task                                                                          |
| ---------- | ----------------------------------------------------------------------------- |
| Weekly     | Node image updates (automated), review security alerts (Defender), failing Jobs |
| Monthly    | Right-sizing review, cost report, image CVE report, certificate expiry check  |
| Quarterly  | Kubernetes minor upgrade, third-party tool upgrades, DR/restore drill, RBAC review |
| Always     | Capacity headroom, quota limits, IP space, PDB sanity                         |

### Backup and DR

- Cluster state should be reproducible from Git (GitOps) + IaC. That's your primary "backup."
- Back up **persistent volumes** and anything not in Git (Azure Backup for AKS / Velero).
- Practice restoring into a fresh cluster. An untested restore is a hope, not a plan.

---

## 32. Extending Kubernetes: CRDs, Controllers, Operators

### The Idea

Kubernetes' built-in objects are just the beginning. A **CustomResourceDefinition (CRD)** adds a new object type to the API (with schema validation, RBAC, `kubectl get`, watch). A **controller** watches those objects and reconciles the world, exactly like the Deployment controller. **CRD + controller encoding operational knowledge = Operator.**

You already used several: `ScaledObject` (KEDA), `SecretProviderClass`, `Rollout` (Argo), `Certificate` (cert-manager), `HTTPRoute` (Gateway API, which is CRD-based).

### A Tiny CRD

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: { name: tenants.platform.contoso.com }
spec:
  group: platform.contoso.com
  scope: Cluster
  names: { plural: tenants, singular: tenant, kind: Tenant }
  versions:
    - name: v1alpha1
      served: true
      storage: true
      subresources: { status: {} }
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [team, costCentre]
              properties:
                team: { type: string }
                costCentre: { type: string }
                cpuQuota: { type: string, default: "20" }
```

```yaml
apiVersion: platform.contoso.com/v1alpha1
kind: Tenant
metadata: { name: orders }
spec: { team: orders, costCentre: CC-1042, cpuQuota: "40" }
```

A controller for `Tenant` would create the namespace, ResourceQuota, LimitRange, default NetworkPolicies, RoleBindings for the team's Entra group and a Workload Identity federation, and keep them in sync. That's a self-service platform feature.

### Writing Controllers

- **Go**: Kubebuilder / controller-runtime (the standard).
- **.NET**: KubeOps or the official `KubernetesClient` with a hand-rolled informer loop.
- Often you don't need code: **Crossplane** compositions, **Kyverno generate** rules, or Helm + GitOps can cover "create these objects when X exists."

Controller design rules: idempotent reconcile, level-triggered (compute from current state, not events), set `ownerReferences` so cleanup cascades, use **finalizers** for external cleanup (and always remove them), write `status.conditions`, use leader election for HA replicas.

### Operators for Stateful Systems

If you must run databases or brokers in-cluster, use a mature operator (CloudNativePG for Postgres, Strimzi for Kafka, the Redis operators) rather than a hand-written StatefulSet. On Azure, managed services usually beat both.

### Gotchas

- **CRDs are cluster-scoped and shared.** Two teams installing different versions of the same operator's CRDs will break each other. CRDs belong to the platform team.
- **Deleting a CRD deletes every instance** of it in the cluster.
- **Stuck finalizers** block deletion of objects and namespaces when the controller is gone.

---

## 33. Multi-Tenancy and Platform Engineering

### Tenancy Spectrum

```
 soft ◀──────────────────────────────────────────────────────────────────────▶ hard
 namespaces + RBAC      + quotas + NetworkPolicy     + dedicated node pools     separate clusters
                        + Pod Security + policy      + separate identities       (per team / per customer)
```

Kubernetes namespaces are a **soft** tenancy boundary: tenants share the kernel, the API server and cluster-scoped resources. That's fine for internal teams who trust each other's intentions but not their YAML. It's not enough for hostile multi-tenancy (running untrusted customer code), which needs separate clusters or sandboxed runtimes (Kata Containers / pod sandboxing on AKS).

### Namespace-as-a-Service Baseline

For every tenant namespace, the platform provisions:

| Object                         | Purpose                                                |
| ------------------------------ | ------------------------------------------------------ |
| Namespace with labels          | Ownership, cost centre, Pod Security `restricted`      |
| RoleBindings                   | Team Entra group gets `edit`-like role in their namespaces only |
| ResourceQuota + LimitRange     | Fair share, no BestEffort pods                         |
| Default-deny NetworkPolicies   | + allow DNS + allow from shared gateway                |
| Managed identity + federation  | Workload Identity for the team's apps                  |
| Gateway access label           | Permission to attach HTTPRoutes to the shared Gateway  |
| GitOps source                  | Flux/Argo app pointing to the team's config repo path  |

Tools that help: Capsule, Hierarchical Namespaces, vCluster (virtual clusters per tenant), or your own `Tenant` CRD from [section 32](#32-extending-kubernetes-crds-controllers-operators).

### The Platform Team's Product

The goal of platform engineering is that an app team never needs to become Kubernetes experts to ship safely:

- **Golden paths**: a template repo with Dockerfile, Helm chart or Kustomize base, pipeline, dashboards and alerts already wired.
- **Guardrails over gates**: admission policies that explain what's wrong, with exemptions via a documented process.
- **Paved defaults**: probes, resources, PDBs, topology spread and security context set by the shared chart.
- **Self-service**: request a namespace/tenant through a PR or a portal (Backstage), not a ticket.
- **Shared services**: ingress, certificates, DNS, observability, secrets, policy, cost reporting.

### Gotchas

- **Noisy neighbours** without quotas and requests. One team's runaway HPA can starve the cluster.
- **Shared cluster-scoped resources** (CRDs, webhooks, StorageClasses, PriorityClasses) need clear ownership.
- **Cost attribution** requires labels and requests; without requests, cost tools can't allocate.

---

## 34. End-to-End: Multi-Region AKS Behind Azure Traffic Manager

This section puts the whole handbook together: the `shop` system from the [running example](#running-example), deployed to two AKS clusters in two regions, with Azure Traffic Manager as the global entry point, one Helm chart for every service, and rolling updates that move region by region.

### The Scenario

| Requirement                                    | Design answer                                                         |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| Survive the loss of a whole Azure region       | Two regions: **East US 2** (primary) and **Central US** (secondary, its Azure pair) |
| UI fast for everyone, fails over automatically | `shop.contoso.com` → Traffic Manager **Performance** routing, active-active |
| API consistent writes against one database     | `api.contoso.com` → Traffic Manager **Priority** routing, active / warm standby |
| Survive a zone failure without a regional failover | Each cluster spans zones 1–3 ([section 21](#21-availability-pdbs-zones-and-disruptions)) |
| Zero-downtime releases                         | Rolling update inside each cluster ([section 7](#7-deployments-and-replicasets)), one region at a time |
| One way to deploy everything                   | A single "golden" Helm chart with per-service and per-region values files |

### Why the UI and API Need Separate Hostnames

Traffic Manager is a **DNS-based** load balancer. It answers "which endpoint should this hostname resolve to?" and then steps out of the way: the client connects straight to the chosen region. It never sees the URL path, headers, cookies or the TLS session.

So "route UI and API differently" cannot mean `/` vs `/api` at Traffic Manager. It means **two hostnames, two Traffic Manager profiles, two routing methods**. Path-based routing still happens, but inside each region at the Gateway.

| Need                                             | Traffic Manager            | Azure Front Door                  |
| ------------------------------------------------ | -------------------------- | --------------------------------- |
| Layer                                            | DNS only                   | L7 reverse proxy at Microsoft's edge |
| Route by path (`/api` vs `/`)                    | No (use separate hostnames) | Yes                              |
| TLS termination, WAF, caching                    | No (each region does it)   | Yes, globally                     |
| Failover speed                                   | Probe interval + DNS TTL + client caching (about 1–2 min) | Seconds, no DNS dependency |
| Non-HTTP protocols                               | Yes (any TCP/UDP endpoint) | No                                |
| Cost and moving parts                            | Very low                   | Higher                            |

Traffic Manager is the right choice when you already terminate TLS and run WAF in each region (here, Application Gateway for Containers), want the cheapest global layer, or front non-HTTP endpoints. Choose Front Door when you need global path routing, edge WAF/CDN or sub-minute failover. In an interview, naming this trade-off is most of the answer.

### Architecture

```
                         Azure DNS zone contoso.com
                         shop.contoso.com  CNAME  contoso-shop-ui.trafficmanager.net
                         api.contoso.com   CNAME  contoso-shop-api.trafficmanager.net
                                    │                              │
                                    ▼                              ▼
                 ┌─ TM profile tm-shop-ui ─────────┐   ┌─ TM profile tm-shop-api ────────┐
                 │ routing:  Performance           │   │ routing:  Priority              │
                 │ probe:    GET /health/ready     │   │ probe:    GET /health/region    │
                 │           Host: shop.contoso.com│   │           Host: api.contoso.com │
                 │ endpoints eastus2, centralus    │   │ eastus2 = 1, centralus = 2      │
                 └─────────────────────────────────┘   └─────────────────────────────────┘
                         DNS answers only: the client connects directly to one region
                    ┌──────────────────────────────┴──────────────────────────────┐
                    ▼                                                             ▼
 ┌──────── East US 2 (primary) ────────────────┐       ┌──────── Central US (secondary) ──────────────┐
 │ App Gateway for Containers + WAF  (TLS)     │       │ App Gateway for Containers + WAF  (TLS)      │
 │   HTTPRoute shop.contoso.com → web          │       │   same HTTPRoutes                            │
 │   HTTPRoute api.contoso.com  → order-api    │       │                                              │
 │ AKS aks-shop-eus2 (zones 1-3), ns shop      │       │ AKS aks-shop-cus (zones 1-3), ns shop        │
 │   web        x2..6                          │       │   web        x2..6   (serving)               │
 │   order-api  x3..10   (serving)             │       │   order-api  x3..10  (warm, probed, idle)    │
 │   notifier   x0..20   KEDA                  │       │   notifier   x0      KEDA                    │
 │   redis      (regional cache)               │       │   redis      (regional cache)                │
 │ Key Vault kv-shop-eus2 · ACR geo-replica    │       │ Key Vault kv-shop-cus · ACR geo-replica      │
 └──────────────────┬──────────────────────────┘       └──────────────────┬───────────────────────────┘
                    │  Server=fog-shop.database.windows.net (failover-group listener)
                    ▼                                                     ▼
       Azure SQL primary (eastus2)  ═══ async geo-replication ═══▶  Azure SQL secondary (centralus)
       Service Bus Premium namespaces paired behind geo-DR alias sb-shop
```

### Choosing the Routing Method per Hostname

| Method        | Answers with                                  | Used here for                       |
| ------------- | --------------------------------------------- | ----------------------------------- |
| **Performance** | Lowest-latency healthy endpoint for the resolver's location | **UI**: stateless static SPA, any region is equally correct |
| **Priority**  | Highest-priority healthy endpoint              | **API**: all writes go to one SQL primary; the other region is a warm standby |
| Weighted      | Endpoints in proportion to weights            | Gradual region migration, testing a new cluster (blue-green clusters, [section 31](#31-upgrades-and-day-2-operations)) |
| Geographic    | Endpoint mapped to the user's geography       | Data residency (EU users must hit EU) |
| Multivalue / Subnet | Several IPs / endpoint per client IP range | Niche: IP endpoints only, internal clients |

Why not active-active for the API? Because the data layer decides. With Azure SQL and a single writable primary, an API pod in Central US would make every write cross regions anyway, adding latency for no availability gain. Active-active API becomes worth it when the data layer is multi-region writable (Cosmos DB multi-region writes) or the API is read-mostly against local replicas. Profiles can also be **nested**: e.g. a Geographic parent for EU vs US, each child a Priority profile across two regions in that geography.

### Request Flow, End to End

A customer in Chicago opens `https://shop.contoso.com`:

1. **DNS.** The resolver follows `shop.contoso.com` → CNAME `contoso-shop-ui.trafficmanager.net`. Traffic Manager sees the resolver's location, picks the lowest-latency **healthy** endpoint (Central US), and answers with a CNAME to that region's AGC frontend FQDN, cached for the profile TTL (30 s).
2. **TLS and L7.** The browser connects to the Central US AGC frontend. AGC terminates TLS with the `shop.contoso.com` certificate (every region must hold valid certs for both hostnames), applies WAF rules and matches the `HTTPRoute` for `shop.contoso.com`.
3. **Cluster.** AGC forwards to Ready pod IPs of the `web` Service ([section 22](#22-networking-deep-dive-cni-kube-proxy-networkpolicy)); nginx serves the SPA.
4. **API call.** The SPA calls `https://api.contoso.com/orders`. A separate DNS lookup hits `tm-shop-api`: Priority routing returns **East US 2** while it's healthy, regardless of where the UI came from. Because the origins differ, the API must allow CORS from `https://shop.contoso.com`.
5. **API to data.** `order-api` in East US 2 authenticates with Workload Identity (its region's managed identity) and connects to the SQL **failover-group listener** `fog-shop.database.windows.net`, which always points at the current primary. Redis is a regional cache; a cold cache after failover is acceptable by design.
6. **Async work.** `order-api` publishes to Service Bus through the geo-DR alias; `notifier` in the active region consumes and KEDA scales it from the queue length ([section 20](#20-autoscaling-hpa-vpa-keda-and-node-scaling)).

### Traffic Manager Configuration (Bicep)

```bicep
var regions = [
  { name: 'eastus2',   priority: 1, agcFqdn: 'a1b2c3d4.fz00.alb.azure.com' }
  { name: 'centralus', priority: 2, agcFqdn: 'e5f6a7b8.fz00.alb.azure.com' }
]

resource ui 'Microsoft.Network/trafficmanagerprofiles@2022-04-01' = {
  name: 'tm-shop-ui'
  location: 'global'
  properties: {
    profileStatus: 'Enabled'
    trafficRoutingMethod: 'Performance'
    dnsConfig: { relativeName: 'contoso-shop-ui', ttl: 30 }
    monitorConfig: {
      protocol: 'HTTPS'
      port: 443
      path: '/health/ready'
      intervalInSeconds: 10            // "fast" probing; 30 is the default and cheaper
      timeoutInSeconds: 5
      toleratedNumberOfFailures: 2     // 3rd consecutive failure → Degraded
      customHeaders: [ { name: 'Host', value: 'shop.contoso.com' } ]   // so the Gateway matches the route
      expectedStatusCodeRanges: [ { min: 200, max: 299 } ]
    }
    endpoints: [for r in regions: {
      name: r.name
      type: 'Microsoft.Network/trafficManagerProfiles/externalEndpoints'
      properties: {
        target: r.agcFqdn
        endpointLocation: r.name       // required for Performance routing on external endpoints
        endpointStatus: 'Enabled'
      }
    }]
  }
}

resource api 'Microsoft.Network/trafficmanagerprofiles@2022-04-01' = {
  name: 'tm-shop-api'
  location: 'global'
  properties: {
    profileStatus: 'Enabled'
    trafficRoutingMethod: 'Priority'
    dnsConfig: { relativeName: 'contoso-shop-api', ttl: 30 }
    monitorConfig: {
      protocol: 'HTTPS'
      port: 443
      path: '/health/region'
      intervalInSeconds: 10
      timeoutInSeconds: 5
      toleratedNumberOfFailures: 2
      customHeaders: [ { name: 'Host', value: 'api.contoso.com' } ]
      expectedStatusCodeRanges: [ { min: 200, max: 299 } ]
    }
    endpoints: [for r in regions: {
      name: r.name
      type: 'Microsoft.Network/trafficManagerProfiles/externalEndpoints'
      properties: {
        target: r.agcFqdn
        priority: r.priority
        endpointStatus: 'Enabled'
      }
    }]
  }
}
```

The custom domains are plain CNAMEs in Azure DNS (`shop` → `contoso-shop-ui.trafficmanager.net`). An apex domain (`contoso.com`) can't be a CNAME; use an Azure DNS **alias record** pointing at the Traffic Manager profile instead.

### Health Endpoints That Tell the Truth

The probe path decides when a whole region is taken out of DNS, so design it deliberately:

| Endpoint          | Checks                                                       | Used by                     |
| ----------------- | ------------------------------------------------------------ | --------------------------- |
| `/health/live`    | Process responsive                                           | Kubernetes liveness         |
| `/health/ready`   | This pod can serve (warm-up done, local deps reachable)      | Kubernetes readiness, UI Traffic Manager probe |
| `/health/region`  | This **region** can serve the API: Ready pods behind the Gateway, regional Key Vault and Redis reachable, and the failover-group listener accepts connections | API Traffic Manager probe |

Two rules:

- **Don't make the regional probe depend on another region.** If `/health/region` in Central US fails whenever East US 2's SQL primary is down, both endpoints go Degraded together. Traffic Manager then returns *all* endpoints (it fails open) and you've built a coin toss.
- **The probe goes through the real path:** DNS name → AGC → HTTPRoute → Service → pod. A green probe then means a user request would work, not just that one pod is alive.

### Per-Region Kubernetes Setup

Both clusters are built from the same Bicep ([section 30](#30-aks-cluster-design)) and the same GitOps repo. What's shared and what differs:

| Same in both regions                                    | Different per region (lives in `values-<region>.yaml`) |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Kubernetes version, node pools across zones 1–3         | Cluster name, resource group                           |
| Namespaces, RBAC, NetworkPolicies, admission policies   | Managed identity client IDs (one identity per app per region) |
| Gateway, HTTPRoutes and hostnames                       | Key Vault URI (`kv-shop-eus2` vs `kv-shop-cus`)        |
| Helm chart version and image **digests** (once promoted) | `region` label and `REGION` env var for telemetry     |
| HPA, PDB, rollout settings                              | Whether this region runs DB migrations (only the SQL primary) |
|                                                         | Standby sizing (HPA `minReplicas`, KEDA idle replicas) |

Shared Azure pieces: ACR with **geo-replication** in both regions (pulls stay local and survive a regional ACR outage), certificates stored in each regional Key Vault, Azure Monitor workspaces per region with one Grafana across both.

Workload Identity per region: the federated credential trusts one cluster's OIDC issuer ([section 24](#24-identity-and-secrets-on-azure)), so each cluster needs its own federated credential. Using a separate managed identity per region keeps a compromised cluster from reaching the other region's Key Vault.

### Data Layer: The Part Kubernetes Doesn't Solve

| Dependency      | Multi-region approach                                                      | Failover behaviour                     |
| --------------- | -------------------------------------------------------------------------- | -------------------------------------- |
| Azure SQL       | **Auto-failover group**, apps use the read-write listener                   | Listener DNS flips to the new primary; async replication means a small RPO |
| Redis           | Regional cache in each cluster (cache-aside)                               | Cold cache in the new region; no data loss because SQL is the source of truth |
| Service Bus     | Premium **geo-disaster recovery alias** (or geo-replication if in-flight messages must survive) | Alias re-points; with geo-DR, messages left in the failed region are not replicated |
| Blob storage    | GZRS / RA-GZRS                                                             | Customer-initiated failover            |
| Secrets         | Key Vault per region, populated by IaC                                     | Independent                            |

Clusters stay stateless and replaceable; a region's AKS cluster is cattle, its data is not.

### The Helm Chart

One golden chart, `shop-app`, deploys every HTTP service. Services and regions differ only in values. This is the "paved road" from [section 33](#33-multi-tenancy-and-platform-engineering): rolling-update settings, probes, PDB, topology spread and security context are written once.

```
charts/shop-app/                       # published to oci://contoso.azurecr.io/helm/shop-app
├── Chart.yaml
├── values.yaml                        # safe defaults for every service
├── values.schema.json                 # rejects typos and missing required values at install time
└── templates/
    ├── _helpers.tpl
    ├── serviceaccount.yaml
    ├── configmap.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── httproute.yaml
    ├── hpa.yaml
    ├── pdb.yaml
    └── job-migrate.yaml

deploy/                                # GitOps repo: what runs where
├── web/
│   ├── values.yaml                    # service-level, all regions
│   ├── values-eastus2.yaml
│   └── values-centralus.yaml
└── order-api/
    ├── values.yaml
    ├── values-eastus2.yaml
    └── values-centralus.yaml
```

Values are layered left to right, later files winning: **chart defaults → service values → region values**.

#### Chart.yaml and default values

```yaml
# Chart.yaml
apiVersion: v2
name: shop-app
description: Golden chart for shop HTTP services
type: application
version: 2.3.0          # chart version: bump when templates or defaults change
appVersion: "1.4.2"     # informational; the image is pinned by digest in values
```

```yaml
# values.yaml (chart defaults)
region: ""                           # required, set per region
image:
  repository: ""                     # required, set per service
  digest: ""                         # required, set per region on promotion
port: 8080

rollout:
  maxSurge: 25%
  maxUnavailable: 0                  # never below desired capacity during a release
  minReadySeconds: 10
  progressDeadlineSeconds: 600
  terminationGracePeriodSeconds: 45
  preStopSleepSeconds: 10

replicaCount: 2                      # only used when autoscaling is off
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilization: 70
pdb:
  maxUnavailable: 1

resources:
  requests: { cpu: 250m, memory: 384Mi }
  limits:   { memory: 512Mi }
probes:
  livePath: /health/live
  readyPath: /health/ready

workloadIdentity:
  clientId: ""                       # empty = no Azure access for this service
config: {}                           # rendered into a ConfigMap, consumed via envFrom

route:
  enabled: true
  gateway: { name: public, namespace: gateway-infra }
  hostnames: []
  pathPrefix: /
  timeout: 30s

migrations:
  enabled: false
  image: { repository: "", digest: "" }
```

#### Templates

```yaml
{{/* templates/_helpers.tpl */}}
{{- define "shop-app.fullname" -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- end }}

{{- define "shop-app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "shop-app.fullname" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{- define "shop-app.labels" -}}
{{ include "shop-app.selectorLabels" . }}
app.kubernetes.io/part-of: shop
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
shop.contoso.com/region: {{ required "region is required" .Values.region }}
{{- end }}
```

The Deployment is the [section 7](#7-deployments-and-replicasets) manifest with every environment-specific value lifted into values. Note the selector uses only the stable labels: it is immutable after creation.

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  revisionHistoryLimit: 5
  minReadySeconds: {{ .Values.rollout.minReadySeconds }}
  progressDeadlineSeconds: {{ .Values.rollout.progressDeadlineSeconds }}
  selector:
    matchLabels: {{- include "shop-app.selectorLabels" . | nindent 6 }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: {{ .Values.rollout.maxSurge }}
      maxUnavailable: {{ .Values.rollout.maxUnavailable }}
  template:
    metadata:
      labels:
        {{- include "shop-app.labels" . | nindent 8 }}
        {{- if .Values.workloadIdentity.clientId }}
        azure.workload.identity/use: "true"
        {{- end }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      serviceAccountName: {{ include "shop-app.fullname" . }}
      terminationGracePeriodSeconds: {{ .Values.rollout.terminationGracePeriodSeconds }}
      securityContext:
        runAsNonRoot: true
        runAsUser: 1654
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: app
          image: "{{ required "image.repository is required" .Values.image.repository }}@{{ required "image.digest is required" .Values.image.digest }}"
          ports:
            - { name: http, containerPort: {{ .Values.port }} }
          env:
            - { name: REGION, value: {{ .Values.region | quote }} }
          envFrom:
            - configMapRef: { name: {{ include "shop-app.fullname" . }} }
          resources: {{- toYaml .Values.resources | nindent 12 }}
          startupProbe:
            httpGet: { path: {{ .Values.probes.livePath }}, port: http }
            failureThreshold: 30
            periodSeconds: 2
          readinessProbe:
            httpGet: { path: {{ .Values.probes.readyPath }}, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: {{ .Values.probes.livePath }}, port: http }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep: { seconds: {{ .Values.rollout.preStopSleepSeconds }} }
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - name: tmp
          emptyDir: {}
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: {{- include "shop-app.selectorLabels" . | nindent 14 }}
```

```yaml
# templates/serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
  {{- with .Values.workloadIdentity.clientId }}
  annotations:
    azure.workload.identity/client-id: {{ . | quote }}
  {{- end }}
automountServiceAccountToken: false     # the Workload Identity webhook projects its own token
---
# templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
data:
  {{- range $key, $value := .Values.config }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
---
# templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
spec:
  selector: {{- include "shop-app.selectorLabels" . | nindent 4 }}
  ports:
    - { name: http, port: 80, targetPort: http }
```

```yaml
# templates/httproute.yaml
{{- if .Values.route.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
spec:
  parentRefs:
    - name: {{ .Values.route.gateway.name }}
      namespace: {{ .Values.route.gateway.namespace }}
  hostnames: {{- toYaml .Values.route.hostnames | nindent 4 }}
  rules:
    - matches: [{ path: { type: PathPrefix, value: {{ .Values.route.pathPrefix }} } }]
      backendRefs: [{ name: {{ include "shop-app.fullname" . }}, port: 80 }]
      timeouts: { request: {{ .Values.route.timeout }} }
{{- end }}
---
# templates/hpa.yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: {{ include "shop-app.fullname" . }} }
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: {{ .Values.autoscaling.targetCPUUtilization }} }
{{- end }}
---
# templates/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ include "shop-app.fullname" . }}
  labels: {{- include "shop-app.labels" . | nindent 4 }}
spec:
  maxUnavailable: {{ .Values.pdb.maxUnavailable }}
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector:
    matchLabels: {{- include "shop-app.selectorLabels" . | nindent 6 }}
```

The migration Job is a Helm hook ([section 15](#15-workload-types-statefulset-daemonset-job-cronjob)), so it runs and must succeed before the Deployment rolls:

```yaml
# templates/job-migrate.yaml
{{- if .Values.migrations.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "shop-app.fullname" . }}-migrate
  labels: {{- include "shop-app.labels" . | nindent 4 }}
  annotations:
    # pre-upgrade: expand the schema before new pods start rolling.
    # post-install (not pre-install): on the very first install the ServiceAccount and
    # ConfigMap this Job uses don't exist yet, because pre-install hooks run before them.
    "helm.sh/hook": post-install,pre-upgrade
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1
  activeDeadlineSeconds: 600
  template:
    metadata:
      labels:
        azure.workload.identity/use: "true"
    spec:
      restartPolicy: Never
      serviceAccountName: {{ include "shop-app.fullname" . }}
      securityContext: { runAsNonRoot: true, runAsUser: 1654, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: migrate
          image: "{{ .Values.migrations.image.repository }}@{{ required "migrations.image.digest is required" .Values.migrations.image.digest }}"
          envFrom:
            - configMapRef: { name: {{ include "shop-app.fullname" . }} }
{{- end }}
```

#### Layered values per service and region

```yaml
# deploy/order-api/values.yaml (all regions)
image:
  repository: contoso.azurecr.io/order-api
route:
  hostnames: [api.contoso.com]
  timeout: 30s
config:
  ConnectionStrings__Sql: "Server=tcp:fog-shop.database.windows.net;Database=shop;Authentication=Active Directory Workload Identity"
  ServiceBus__Namespace: sb-shop.servicebus.windows.net      # geo-DR alias
  Redis__Endpoint: redis.shop.svc.cluster.local:6379
  Cors__AllowedOrigins: https://shop.contoso.com
migrations:
  image: { repository: contoso.azurecr.io/order-db-migrate }
```

```yaml
# deploy/order-api/values-eastus2.yaml
region: eastus2
image:
  digest: sha256:4b1e...                 # promoted here second
migrations:
  enabled: true                          # exactly one region migrates: the SQL primary
  image: { digest: sha256:9c0d... }
workloadIdentity:
  clientId: 3f2a0c1e-...-eus2
config:
  KeyVault__Uri: https://kv-shop-eus2.vault.azure.net/
```

```yaml
# deploy/order-api/values-centralus.yaml
region: centralus
image:
  digest: sha256:4b1e...                 # promoted here first
migrations:
  enabled: false
workloadIdentity:
  clientId: 8d7e6f5a-...-cus
config:
  KeyVault__Uri: https://kv-shop-cus.vault.azure.net/
autoscaling:
  minReplicas: 3                         # warm standby must take full load in minutes; not 1
```

```yaml
# deploy/web/values.yaml (all regions)
image:
  repository: contoso.azurecr.io/web
route:
  hostnames: [shop.contoso.com]
autoscaling:
  minReplicas: 2
  maxReplicas: 6
resources:
  requests: { cpu: 50m, memory: 64Mi }
  limits:   { memory: 128Mi }
```

Helm deep-merges maps but **replaces lists**: a region file that sets `route.hostnames` replaces the whole list, it doesn't append. `config` above works per key because it's a map.

#### Validating and installing

```bash
helm lint charts/shop-app -f deploy/order-api/values.yaml -f deploy/order-api/values-eastus2.yaml
helm template order-api charts/shop-app -n shop \
  -f deploy/order-api/values.yaml -f deploy/order-api/values-eastus2.yaml \
  | kubeconform -strict -summary -schema-location default \
      -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'

helm package charts/shop-app && helm push shop-app-2.3.0.tgz oci://contoso.azurecr.io/helm

# what would change in this region, before changing it (helm-diff plugin)
helm diff upgrade order-api oci://contoso.azurecr.io/helm/shop-app --version 2.3.0 -n shop \
  -f deploy/order-api/values.yaml -f deploy/order-api/values-centralus.yaml
```

`helm upgrade --wait` (implied by `--atomic`) waits for the Deployment's rolling update to finish, the same check as `kubectl rollout status`; if the rollout fails or times out, `--atomic` rolls the release back to the previous revision.

### Releasing Across Regions

Within a cluster, a release is a rolling update. Across clusters, it's a **ring rollout**: never change both regions at once, so a bad release can always be escaped by DNS.

```
 build once → push by digest → sign
    │
    ▼
 ring 0: Central US (standby for API, live for part of UI traffic)
    helm upgrade / Git PR to values-centralus.yaml
    → migrations: not here (secondary)
    → rolling update: maxSurge 25%, maxUnavailable 0, readiness-gated
    → smoke tests pinned to this region, bypassing Traffic Manager
    → soak: watch error rate and latency SLOs
    │
    ▼
 ring 1: East US 2 (primary)
    → pre-upgrade hook: expand-only DB migration (old code still works with it)
    → rolling update
    → smoke tests + soak
    │
    ▼
 later release: contract migration (drop old columns) once no region runs the old version
```

Push model, one region at a time:

```bash
for region in centralus eastus2; do
  az aks get-credentials -g "rg-shop-$region" -n "aks-shop-$region" --overwrite-existing
  helm upgrade --install order-api oci://contoso.azurecr.io/helm/shop-app --version 2.3.0 -n shop \
    -f deploy/order-api/values.yaml -f "deploy/order-api/values-$region.yaml" \
    --atomic --timeout 15m

  # smoke test this region directly: real hostname, TLS and Host header, but forced to this region's AGC
  agc=$(jq -r ".\"$region\"" agc-frontends.json)
  curl -fsS --connect-to "api.contoso.com:443:$agc:443" https://api.contoso.com/health/region || exit 1
done
```

GitOps pull model: one Argo CD `ApplicationSet` stamps an Application per cluster; promotion is a PR that changes the digest in `values-centralus.yaml`, then a second PR for `values-eastus2.yaml`.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: order-api
  namespace: argocd
spec:
  goTemplate: true
  generators:
    - list:
        elements:
          - { region: centralus, server: "https://aks-shop-cus-1a2b.hcp.centralus.azmk8s.io:443" }
          - { region: eastus2,   server: "https://aks-shop-eus2-3c4d.hcp.eastus2.azmk8s.io:443" }
  template:
    metadata:
      name: "order-api-{{ .region }}"
    spec:
      project: shop
      sources:
        - repoURL: contoso.azurecr.io/helm          # OCI chart repo
          chart: shop-app
          targetRevision: 2.3.0
          helm:
            releaseName: order-api
            valueFiles:
              - $values/deploy/order-api/values.yaml
              - "$values/deploy/order-api/values-{{ .region }}.yaml"
        - repoURL: https://github.com/contoso/shop-deploy.git
          targetRevision: main
          ref: values                                # exposes this repo as $values
      destination:
        server: "{{ .server }}"
        namespace: shop
      syncPolicy:
        automated: { prune: true, selfHeal: true }
```

### Failover Walkthrough: East US 2 Goes Down

```
 t+0s     East US 2 AGC / cluster stops answering
 t+10..30s  Traffic Manager probes fail (interval 10s, tolerated failures 2) → East US 2 Degraded
          tm-shop-ui:  Performance now answers Central US for everyone
          tm-shop-api: Priority now answers Central US (priority 2)
 t+30..90s  Cached DNS answers expire (TTL 30s); browsers and resolvers that over-cache take longer
          UI fully served from Central US
          API in Central US serves reads; writes fail until SQL fails over ↓
 t+?      Azure SQL failover group fails over
          (automatic after its grace period, or a forced failover triggered by on-call)
          fog-shop listener now points at Central US; API writes succeed
          HPA scales order-api and web for the doubled load; cluster autoscaler adds nodes
 after    Promote: set migrations.enabled=true in values-centralus.yaml, false in eastus2
          Swap API endpoint priorities if Central US is to stay primary
          Failback later, deliberately, during a quiet period
```

What makes this work, or not:

- **Standby capacity.** The surviving region must absorb 100% of traffic. HPA reacts in a minute; new nodes take several. Keep `minReplicas` and node pool minimums sized so the standby can carry most of the load before scale-out finishes.
- **SQL failover is a business decision.** Automatic failover after a grace period trades possible data loss (async replication) for availability. Many teams keep it manual and make it the first runbook step.
- **Practice it.** Disable the primary endpoint during a game day and measure real failover time from several networks.

### Planned Maintenance: Draining a Region

For blue-green cluster upgrades ([section 31](#31-upgrades-and-day-2-operations)), or anything risky, take a region out of DNS on purpose instead of waiting for probes to fail:

```bash
az network traffic-manager endpoint update -g rg-shop-global --profile-name tm-shop-ui \
  --type externalEndpoints -n centralus --endpoint-status Disabled
az network traffic-manager endpoint update -g rg-shop-global --profile-name tm-shop-api \
  --type externalEndpoints -n centralus --endpoint-status Disabled

# wait at least TTL + a margin, watch AGC request metrics fall to ~0, then do the work
# re-enable with --endpoint-status Enabled, verify probes are Online, soak, then do the other region
```

### Gotchas

- **Every region needs valid certificates for every global hostname.** Traffic Manager doesn't terminate TLS; the browser validates the cert presented by whichever region DNS picked. Renewal must happen in both regions (cert-manager per cluster with DNS-01, or a shared Key Vault certificate replicated by IaC).
- **Traffic Manager HTTPS probes don't validate certificates.** An expired cert in one region keeps it "Online" while users get TLS errors. Monitor certificate expiry separately.
- **DNS caching makes failover slower than the math.** Some resolvers and long-lived clients (connection pools, mobile apps) ignore or stretch TTLs. Front Door avoids this if failover time matters.
- **SPA version skew.** During a ring rollout, a browser can load `index.html` (v2) from one region and later fetch hashed JS chunks from the other region (v1) after a DNS change, getting 404s. Keep the previous release's assets in the web image, or serve static assets from geo-redundant storage/CDN with immutable hashed filenames.
- **Cookies and data-protection keys.** If the API uses cookies or ASP.NET Core data protection, both regions must share the key ring (Blob storage + Key Vault), or users get logged out on failover. Stateless bearer tokens avoid this.
- **Migrations must run once, against the primary.** Running the hook in both regions races on the same database. Toggle it per region in values, and keep migrations expand/contract so both versions work during the ring rollout.
- **Helm list values replace, not merge.** A region file that sets `route.hostnames: [api.contoso.com]` silently drops any hostname the service file added.
- **Region-specific drift.** Anything set by hand in one cluster breaks the "identical regions" assumption that failover depends on. Everything goes through Git; `helm diff` or Argo CD's diff should show only the intended per-region values.
- **Cost.** A warm standby region is real money. Decide RTO first, then size the standby: active-active (cost ×2, instant), warm (scaled down, minutes), or cold (rebuilt from IaC and GitOps, hours).

---

## 35. Production Readiness Checklist

### Workload

- [ ] Image built per the Docker handbook checklist; deployed **by digest** from your ACR
- [ ] Deployment (or the right controller for the job); no bare pods
- [ ] Startup, readiness and liveness probes; liveness checks the process only
- [ ] CPU/memory requests from measurement; memory limit set; CPU limit a deliberate choice
- [ ] .NET/Node runtime settings aligned with limits (`DOTNET_PROCESSOR_COUNT`, GC limit, `--max-old-space-size`)
- [ ] `preStop` sleep + SIGTERM handling + `terminationGracePeriodSeconds` > preStop + drain
- [ ] RollingUpdate with `maxUnavailable: 0` (or justified alternative); `minReadySeconds`
- [ ] ≥ 2 replicas (≥ 3 across zones for critical paths), topology spread across zones and nodes
- [ ] PodDisruptionBudget that allows at least one eviction
- [ ] HPA or KEDA with sane min/max and scale-down stabilisation; no `replicas` in manifest
- [ ] Config via ConfigMap with hash-based rollout; no secrets in Git
- [ ] Migrations as a Job before rollout; schema changes backward compatible
- [ ] Recommended labels and owner annotations

### Security

- [ ] Namespace enforces Pod Security `restricted`
- [ ] Non-root, read-only root FS, drop ALL capabilities, no privilege escalation, seccomp RuntimeDefault
- [ ] Dedicated ServiceAccount; token automount off unless needed
- [ ] Workload Identity for Azure access; Key Vault via CSI for unavoidable secrets
- [ ] Default-deny NetworkPolicy with explicit allows (including DNS)
- [ ] RBAC: team groups scoped to namespaces; CI scoped to target namespaces; no shared cluster-admin
- [ ] Admission policy: registry allow-list, digest pinning, signature verification, required resources/probes
- [ ] Local accounts disabled; private API server or authorised IPs
- [ ] Defender for Containers enabled; audit logs collected

### Networking and Traffic

- [ ] Ingress via Gateway API / Application Gateway for Containers or app routing add-on; TLS from Key Vault or cert-manager
- [ ] WAF in front of public endpoints
- [ ] Forwarded headers configured in the app; timeouts and body limits set on routes
- [ ] Egress via NAT Gateway or firewall; Private Endpoints for Azure PaaS dependencies
- [ ] CIDRs planned to avoid overlap with peered networks

### Operations

- [ ] Logs to Log Analytics (ContainerLogV2) or equivalent, with retention and cost controls
- [ ] Managed Prometheus + Grafana dashboards; alerts for restarts, OOM, availability, throttling, node health, PVC usage
- [ ] Distributed tracing via OpenTelemetry with Kubernetes resource attributes
- [ ] GitOps or pipeline deployments only; drift detection; no manual `kubectl edit` in prod
- [ ] Progressive delivery with automated rollback for critical services
- [ ] Cluster from IaC; upgrade channels and maintenance windows configured
- [ ] Deprecated API scanning in CI; quarterly upgrade cadence
- [ ] Backup for PVs; restore drill performed
- [ ] Runbooks for the playbook in section 29; on-call knows `kubectl debug`

---

# Part V: Interview Prep

## 36. Interview Questions and Answers

### Beginner

**Q1. What is Kubernetes and what problem does it solve?**
A container orchestrator: you declare desired state (which images, how many replicas, how they're exposed and configured) through an API, and controllers continuously reconcile the cluster toward it. It handles placement, self-healing, rollouts, service discovery, scaling and configuration across many machines.

**Q2. What is a Pod, and why not just schedule containers?**
A Pod is one or more containers that share a network namespace (one IP, localhost), volumes and lifecycle, and are always co-scheduled on one node. It lets tightly coupled helpers (sidecars) live with the app while keeping one process per container.

**Q3. Deployment vs ReplicaSet vs Pod?**
Pods run containers. A ReplicaSet keeps N identical pods running. A Deployment manages ReplicaSets to provide declarative rolling updates and rollback: each template change creates a new ReplicaSet and shifts replicas to it.

**Q4. What is a Service and why do you need one?**
A stable virtual IP and DNS name in front of a label-selected set of pods, load-balancing across the Ready ones. Pods are ephemeral with changing IPs; the Service is the stable address.

**Q5. ClusterIP vs NodePort vs LoadBalancer?**
ClusterIP is internal-only. NodePort additionally opens a port on every node. LoadBalancer additionally provisions a cloud load balancer pointing at those node ports. Each builds on the previous one.

**Q6. ConfigMap vs Secret?**
Both inject configuration as env vars or files. Secrets are intended for sensitive data: base64-encoded, not shown by `describe`, mounted in tmpfs, and can be encrypted at rest. Base64 isn't encryption; access control and external secret stores matter more.

**Q7. What are namespaces for?**
Scoping names, RBAC, quotas, limit ranges and policies. They are not network isolation by themselves; NetworkPolicy is needed for that.

**Q8. What happens if you delete a pod managed by a Deployment?**
The ReplicaSet controller notices fewer pods than desired and creates a replacement (new name, possibly new node and IP).

### Intermediate

**Q9. Explain liveness, readiness and startup probes.**
Startup: has the app finished starting? Liveness and readiness wait for it. Readiness: should this pod receive traffic now? Failure removes it from endpoints without restart. Liveness: is the process wedged? Failure restarts the container. Liveness must not check external dependencies or a dependency outage restarts every pod.

**Q10. Requests vs limits?**
Requests are what the scheduler reserves and what HPA utilisation is measured against. Limits are enforced by the kernel: exceeding memory gets you OOMKilled, exceeding CPU gets you throttled. QoS class (Guaranteed, Burstable, BestEffort) derives from them and decides eviction order.

**Q11. Why might you not set CPU limits?**
CFS quota throttles a container when it uses its quota within a 100 ms period, even if the node has idle CPU, causing latency spikes. With requests set, contention is already handled fairly by CPU shares. Limits still make sense for strict multi-tenant isolation or predictable cost. Note .NET sizes itself from the CPU limit, so without one set `DOTNET_PROCESSOR_COUNT`.

**Q12. How does a rolling update work and how do you make it zero-downtime?**
The Deployment creates a new ReplicaSet and scales it up while scaling the old one down, bounded by `maxSurge` and `maxUnavailable`. For zero downtime: accurate readiness probes, `maxUnavailable: 0`, a preStop sleep so endpoint removal propagates before SIGTERM, graceful drain within `terminationGracePeriodSeconds`, PDBs, and backward-compatible schemas because two versions run concurrently.

**Q13. Ingress vs Gateway API?**
Both route external HTTP traffic to Services. Ingress is a single object with limited features; anything advanced is controller-specific annotations. Gateway API separates infrastructure (GatewayClass, Gateway) from app routing (HTTPRoute), supports header matching, traffic weights, timeouts and cross-namespace attachment portably. It's the successor for new designs.

**Q14. How do you run database migrations in Kubernetes?**
As a Job (an EF Core migration bundle image) run by the pipeline, a Helm pre-upgrade hook or an Argo CD sync wave before the new app version, with migrations written expand/contract so old and new app versions both work. Not on app startup, where N replicas race.

**Q15. StatefulSet vs Deployment?**
StatefulSets give each replica a stable ordinal name, stable DNS via a headless Service and its own PVC that follows it, with ordered start/stop. Deployments treat pods as interchangeable. A StatefulSet doesn't provide replication or failover; the app or operator must.

**Q16. Kustomize vs Helm?**
Kustomize patches plain YAML with overlays, no templating, built into kubectl: good for your own apps across environments. Helm is a templating and packaging tool with releases and rollbacks: the standard for distributing third-party software and reusable charts. Many teams use both.

### Advanced

**Q17. Walk through what happens when you `kubectl apply` a Deployment.**
kubectl sends the object to the API server: authentication, RBAC authorisation, mutating admission, schema validation, validating admission, persisted to etcd. The Deployment controller creates a ReplicaSet; the ReplicaSet controller creates Pods; the scheduler filters and scores nodes and binds each pod; the kubelet on that node pulls the image via containerd, CNI assigns an IP, containers start and probes run; when Ready, the EndpointSlice controller adds the pod to the Service and kube-proxy/eBPF updates routing on every node.

**Q18. A pod is Pending. How do you debug it?**
`kubectl describe pod` events: insufficient CPU/memory (requests too large or no capacity, check the autoscaler), node affinity/selector or taint mismatch, PVC not bound or zonal volume conflict, quota exceeded (that shows on the ReplicaSet instead). Compare requests against `kubectl describe node` allocatable.

**Q19. A pod is in CrashLoopBackOff. How do you debug it?**
`kubectl logs --previous` for the app error; `describe` for exit code and reason (137/OOMKilled → memory; liveness failures → probe config; 127 → wrong command); check ConfigMap/Secret values; if it dies too fast to inspect, `kubectl debug --copy-to` with the command overridden to `sleep`.

**Q20. Users see 502s for a few seconds during every deploy. Why?**
The termination race: endpoint removal and SIGTERM happen in parallel, so proxies still send traffic to a pod that has stopped listening. Add a preStop sleep (5–15s), keep serving during it, then drain; ensure the grace period covers both. Also check readiness so new pods aren't added early, and `maxUnavailable: 0`.

**Q21. How does the HPA calculate replicas, and what can go wrong?**
`desired = ceil(current × currentMetric / target)`, with CPU measured as a percentage of requests. Problems: missing requests (no metric), inflated requests (never scales), a `replicas` field in Git fighting it, scale-up slower than traffic spikes (needs headroom and node autoscaling), flapping (tune `behavior` stabilisation windows).

**Q22. How do pods get Azure credentials securely on AKS?**
Workload Identity: the cluster's OIDC issuer signs a projected ServiceAccount token; a federated identity credential on a user-assigned managed identity trusts that issuer + subject (`system:serviceaccount:ns:name`); Azure.Identity exchanges the token for an Entra ID access token. No secrets stored. Key Vault secrets, when still needed, come via the Secrets Store CSI driver with the same identity.

**Q23. How would you isolate namespaces from each other?**
Default-deny NetworkPolicies with explicit allows (including DNS), on a dataplane that enforces them; RBAC per team; Pod Security restricted; quotas; separate workload identities; optionally dedicated node pools via taints/affinity. For hostile tenants, separate clusters or sandboxed runtimes.

**Q24. What is a PodDisruptionBudget and what are the pitfalls?**
It limits how many pods of a set can be voluntarily evicted at once (drains, upgrades, autoscaler). Pitfalls: `maxUnavailable: 0` or `minAvailable` equal to replica count blocks node drains and upgrades forever; it doesn't protect against involuntary failures or rollouts; unhealthy pods can block evictions unless `unhealthyPodEvictionPolicy: AlwaysAllow`.

**Q25. Why do gRPC or HTTP/2 services load-balance badly behind a ClusterIP Service?**
kube-proxy balances per TCP connection, and HTTP/2 multiplexes all requests over one long-lived connection, so a client sticks to one pod. Fix with client-side balancing over a headless Service, a service mesh / L7 proxy, or periodic connection recycling.

**Q26. Explain taints/tolerations vs node affinity.**
Taints repel pods from nodes unless the pod tolerates them; affinity attracts pods to nodes with matching labels. To dedicate a pool you need both: the taint keeps others out, the affinity keeps your pods in.

### Expert / Platform

**Q27. How does Kubernetes stay consistent if a controller crashes mid-operation?**
Controllers are level-triggered and idempotent: on restart they re-list current state from the API server and recompute the diff from desired state, rather than replaying events. Optimistic concurrency via `resourceVersion` prevents lost updates; leader election ensures one active instance.

**Q28. How do you upgrade an AKS cluster safely?**
Check for removed APIs (kubent/pluto, AKS deprecation detection), upgrade non-prod first, ensure PDBs allow evictions and there's surge capacity (IPs, quota), upgrade controllers/add-ons first if required, then control plane, then node pools with surge, inside a maintenance window, watching workloads. Automate patch and node image updates via auto-upgrade channels. For high-risk changes, blue-green clusters behind Front Door.

**Q29. What would you put in a platform for 20 teams on shared AKS?**
IaC-built clusters; GitOps for infrastructure and apps; namespace-as-a-service (quotas, limit ranges, default-deny network policies, Pod Security restricted, RBAC from Entra groups, Workload Identity); shared Gateway with per-team HTTPRoutes; cert-manager/Key Vault; managed Prometheus/Grafana and logs with per-team views; admission policies with audit-first rollout; a golden-path template repo and shared Helm chart; cost attribution via labels; documented upgrade cadence.

**Q30. When would you write an operator?**
When a recurring operational procedure (provisioning, failover, backup, scaling logic, tenant setup) can be expressed as reconciling a declarative custom resource, and existing tools (Helm, Kyverno generate, Crossplane) can't express it cleanly. Build it with controller-runtime: idempotent reconcile, owner references, finalizers for external cleanup, status conditions, leader election.

**Q31. Container Apps or AKS for a team coming from App Service?**
Container Apps for HTTP APIs and event-driven workers when you want scale-to-zero, KEDA, revisions and Dapr without operating a cluster. AKS when you need the full Kubernetes API: DaemonSets, CRDs/operators, custom networking or mesh, GPU/Windows pools, or a multi-team platform. The images, health endpoints, identity model and container contract are the same in both.

**Q32. What happens to running workloads if the AKS control plane is unavailable?**
Running pods keep running and Services keep routing (kube-proxy rules are already programmed on nodes). But nothing reconciles: crashed pods aren't rescheduled to other nodes, HPA doesn't scale, deployments and kubectl fail, and new endpoints aren't propagated. This is why the Standard tier SLA matters for production.

**Q33. Design a multi-region AKS deployment with Traffic Manager as the entry point for a UI and an API.**
Two identical, zone-redundant AKS clusters in paired regions, each with its own Application Gateway for Containers terminating TLS for both hostnames. Traffic Manager is DNS-only, so UI and API get separate hostnames and profiles: the stateless UI uses Performance routing (active-active), the API uses Priority routing (active / warm standby) because writes go to one Azure SQL primary behind a failover-group listener. Probes go through the real path to a region-scoped health endpoint that doesn't depend on the other region. One Helm chart with per-region values, released region by region (standby first), with expand/contract migrations run only in the primary. Mention Front Door as the alternative when you need path routing at the edge, global WAF or faster failover. Details in [section 34](#34-end-to-end-multi-region-aks-behind-azure-traffic-manager).

**Q34. Walk through a rolling update with `maxSurge: 1, maxUnavailable: 0`.**
The controller creates one pod from the new ReplicaSet (desired + 1 total), waits until it's Ready for `minReadySeconds`, then scales the old ReplicaSet down by one; that pod leaves Service endpoints, runs `preStop`, gets SIGTERM. Repeat until the old ReplicaSet is at zero. Capacity never drops below desired; a pod that never becomes Ready stalls the rollout without an outage until `progressDeadlineSeconds` marks it failed. Rollouts ignore PDBs, and Kubernetes doesn't roll back by itself: the pipeline, `helm --atomic` or Argo Rollouts does.

**Q35. How do you structure a Helm chart for many services and regions?**
One golden chart that owns the safe defaults (rolling-update strategy, probes, PDB, topology spread, security context, checksum annotation for config), with required values enforced by `required` and `values.schema.json`. Values layer chart defaults → service file → region file; image digests and identities live in the region file so promotion is a per-region change. Lint, render and kubeconform in CI; `helm diff` before applying; publish the chart as an OCI artifact; remember lists replace rather than merge.

---

## 37. kubectl Cheat Sheet

### Context and Discovery

```bash
kubectl config get-contexts
kubectl config use-context aks-shop-prod
kubectl config set-context --current --namespace=shop
kubectl api-resources
kubectl explain deploy.spec.template.spec.containers.resources
kubectl version
kubectl cluster-info
```

### Viewing

```bash
kubectl get pods -o wide -n shop
kubectl get pods -A --field-selector status.phase!=Running
kubectl get pods -l app.kubernetes.io/name=order-api -o yaml
kubectl get deploy,rs,po,svc,ing,hpa,pdb -n shop
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState}'
kubectl get pods --sort-by=.status.containerStatuses[0].restartCount
kubectl describe pod <pod>
kubectl top pods --containers -n shop
kubectl top nodes
```

### Applying and Rolling Out

```bash
kubectl diff -k k8s/overlays/prod
kubectl apply -k k8s/overlays/prod --server-side
kubectl apply -f manifest.yaml --dry-run=server
kubectl rollout status deploy/order-api -n shop --timeout=5m
kubectl rollout history deploy/order-api -n shop
kubectl rollout undo deploy/order-api -n shop
kubectl rollout restart deploy/order-api -n shop
kubectl scale deploy/order-api --replicas=5 -n shop
kubectl wait --for=condition=available deploy/order-api -n shop --timeout=5m
kubectl wait --for=condition=complete job/order-db-migrate -n shop --timeout=10m
```

### Debugging

```bash
kubectl logs <pod> -c <container> --previous --tail=200
kubectl logs -l app.kubernetes.io/name=order-api --prefix -f
kubectl exec -it <pod> -- sh
kubectl debug -it <pod> --image=nicolaka/netshoot --target=order-api
kubectl debug <pod> -it --copy-to=dbg --container=order-api -- sh
kubectl debug node/<node> -it --image=busybox
kubectl run tmp --rm -it --image=nicolaka/netshoot --restart=Never -- bash
kubectl port-forward svc/order-api 5000:80 -n shop
kubectl get events -n shop --sort-by=.lastTimestamp
kubectl get endpointslices -l kubernetes.io/service-name=order-api -n shop
kubectl cp shop/<pod>:/tmp/dump.dmp ./dump.dmp
```

### Nodes

```bash
kubectl get nodes -L topology.kubernetes.io/zone,kubernetes.azure.com/agentpool
kubectl describe node <node>
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
kubectl taint nodes <node> key=value:NoSchedule
```

### RBAC and Security

```bash
kubectl auth can-i '*' '*' -n shop
kubectl auth can-i --list --as=system:serviceaccount:shop:order-api -n shop
kubectl auth whoami
kubectl get rolebindings,clusterrolebindings -A -o wide | grep <group-or-user>
kubectl label ns shop pod-security.kubernetes.io/enforce=restricted
```

### Config and Secrets

```bash
kubectl create configmap order-api-config --from-env-file=prod.env --dry-run=client -o yaml
kubectl create secret generic s --from-literal=K=V --dry-run=client -o yaml
kubectl get secret s -o jsonpath='{.data.K}' | base64 -d
```

### Helm

```bash
helm repo add kedacore https://kedacore.github.io/charts && helm repo update
helm upgrade --install order-api ./charts/order-api -n shop -f values-prod.yaml --atomic
helm list -A
helm history order-api -n shop
helm rollback order-api <revision> -n shop
helm template order-api ./charts/order-api -f values-prod.yaml
helm get values order-api -n shop
```

### AKS

```bash
az aks get-credentials -g rg-shop -n aks-shop
kubelogin convert-kubeconfig -l azurecli
az aks get-upgrades -g rg-shop -n aks-shop -o table
az aks upgrade -g rg-shop -n aks-shop --kubernetes-version <version>
az aks nodepool list -g rg-shop --cluster-name aks-shop -o table
az aks nodepool add -g rg-shop --cluster-name aks-shop -n spot --priority Spot --spot-max-price -1 \
  --node-taints kubernetes.azure.com/scalesetpriority=spot:NoSchedule --enable-cluster-autoscaler --min-count 0 --max-count 10
az aks update -g rg-shop -n aks-shop --attach-acr contoso
az aks check-acr -g rg-shop -n aks-shop --acr contoso.azurecr.io
az aks update -g rg-shop -n aks-shop --enable-oidc-issuer --enable-workload-identity
az aks stop -g rg-shop -n aks-shop-dev        # and az aks start
```

---

**Next topics:** service mesh in depth (Istio/Cilium mTLS and L7 policy), Dapr for microservice building blocks, and multi-region active-active design on AKS. The [microservices notes](../microservices/microservices_interview_qa.md) cover the architectural side of the workloads this handbook runs.
