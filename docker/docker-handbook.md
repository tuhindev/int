# Docker Handbook: Beginner to Production

## Table of Contents

**Part I: Foundations (Beginner)**

1. [Why Containers Exist](#1-why-containers-exist)
2. [How Docker Actually Works](#2-how-docker-actually-works)
3. [Installing and First Commands](#3-installing-and-first-commands)
4. [Images, Layers, Tags and Digests](#4-images-layers-tags-and-digests)
5. [Writing Your First Dockerfile](#5-writing-your-first-dockerfile)
6. [Container Networking Basics](#6-container-networking-basics)
7. [Storage: Volumes, Bind Mounts and tmpfs](#7-storage-volumes-bind-mounts-and-tmpfs)
8. [Configuration and Environment Variables](#8-configuration-and-environment-variables)

**Part II: Building Real Applications (Intermediate)**

9. [Multi-Stage Builds for .NET, Node and SPAs](#9-multi-stage-builds-for-net-node-and-spas)
10. [Build Cache and BuildKit](#10-build-cache-and-buildkit)
11. [Choosing Base Images](#11-choosing-base-images)
12. [Docker Compose for Local Environments](#12-docker-compose-for-local-environments)
13. [Developer Workflow: Hot Reload, Debugging, Dev Containers](#13-developer-workflow-hot-reload-debugging-dev-containers)
14. [Building .NET Images Without a Dockerfile](#14-building-net-images-without-a-dockerfile)

**Part III: Production Engineering (Advanced)**

15. [Under the Hood: Namespaces, cgroups, OverlayFS](#15-under-the-hood-namespaces-cgroups-overlayfs)
16. [Process Lifecycle: PID 1, Signals, Graceful Shutdown](#16-process-lifecycle-pid-1-signals-graceful-shutdown)
17. [Resource Limits and Runtime Memory Behavior](#17-resource-limits-and-runtime-memory-behavior)
18. [Health Checks](#18-health-checks)
19. [Logging and Observability](#19-logging-and-observability)
20. [Container Security Hardening](#20-container-security-hardening)
21. [Supply Chain: Scanning, SBOM, Signing](#21-supply-chain-scanning-sbom-signing)
22. [Multi-Architecture Images](#22-multi-architecture-images)
23. [Registries and Azure Container Registry](#23-registries-and-azure-container-registry)
24. [CI/CD Pipelines for Images](#24-cicd-pipelines-for-images)
25. [Stateful Pitfalls for .NET Apps in Containers](#25-stateful-pitfalls-for-net-apps-in-containers)
26. [Windows Containers](#26-windows-containers)
27. [Troubleshooting Playbook](#27-troubleshooting-playbook)

**Part IV: Bridge to Kubernetes (Expert)**

28. [The Container Contract for Orchestrators](#28-the-container-contract-for-orchestrators)
29. [Docker to Kubernetes Concept Map](#29-docker-to-kubernetes-concept-map)
30. [From Compose to Kubernetes Manifests](#30-from-compose-to-kubernetes-manifests)
31. [Azure Hosting Options for Containers](#31-azure-hosting-options-for-containers)
32. [Production Readiness Checklist](#32-production-readiness-checklist)

**Part V: Interview Prep**

33. [Interview Questions and Answers](#33-interview-questions-and-answers)
34. [Command Cheat Sheet](#34-command-cheat-sheet)

## How to Read This Handbook

This is written for an engineer who already ships C#/.NET, Node.js and Azure PaaS workloads (App Service, Functions, Azure SQL, Service Bus, Key Vault) and wants to move from "I can run `docker build`" to "I can design, harden and operate container images that are ready for production Kubernetes."

- **Part I** builds the mental model. Skim it if you already use Docker daily, but read section 2, because most production bugs come from a wrong mental model of what a container is.
- **Part II** is about building images well: small, fast to build, reproducible.
- **Part III** is where production problems live: signals, memory limits, security, supply chain, registries, CI/CD.
- **Part IV** maps everything onto Kubernetes concepts so the separate Kubernetes topic starts from solid ground.

Each major topic follows: **Problem → Concept → Code → Gotchas**.

### Running Example

The same small system is used throughout so the snippets connect:

```
                 ┌──────────────┐
  browser ──────▶│  web (React) │  nginx serving a SPA
                 └──────┬───────┘
                        │ /api
                 ┌──────▼───────────┐      ┌──────────────┐
                 │ order-api (.NET) │─────▶│  SQL Server  │
                 └──────┬───────────┘      └──────────────┘
                        │ publishes events
                 ┌──────▼───────┐          ┌──────────────┐
                 │    Redis     │◀─────────│ notifier     │
                 │ (queue/cache)│          │ (Node worker)│
                 └──────────────┘          └──────────────┘
```

### Translating From Azure PaaS

| You know (Azure PaaS)                    | Container equivalent                                          |
| ---------------------------------------- | ------------------------------------------------------------- |
| App Service "stack" (.NET 8, Node 22)    | Base image (`mcr.microsoft.com/dotnet/aspnet`, `node`)        |
| Deployment zip / Web Deploy              | Image pushed to a registry                                    |
| App Settings / Connection Strings        | Environment variables                                         |
| Key Vault references                     | Secrets injected at runtime (env/file), or Managed Identity   |
| Deployment slots + swap                  | New image tag + rolling/blue-green deploy                     |
| "Always On" + Health check path          | Health checks / liveness and readiness probes                 |
| Scale out (instance count)               | Replicas                                                      |
| Kudu console                             | `docker exec` / `kubectl exec`                                |
| App Service logs to Log Analytics        | stdout/stderr collected by the platform                       |

The big shift: in PaaS the platform owns the OS, runtime and patching. With containers **you own everything inside the image**, including the OS packages and their CVEs. The platform only owns the kernel and the orchestration.

---

# Part I: Foundations (Beginner)

## 1. Why Containers Exist

### The Problem

A .NET API works on your laptop. On the build agent it fails because the agent has a different SDK patch. In production it fails because the VM is missing `libgdiplus` or ICU, or has a different OpenSSL. The Node worker needs Node 22 but the shared VM runs Node 18 for another team's app. Every environment drifts, and "works on my machine" becomes a recurring incident.

Classic fixes each have a cost:

- **One VM per app**: isolation is good, but each VM carries a full OS, boots in minutes, and wastes RAM.
- **Shared servers**: cheap, but dependency conflicts and noisy neighbours.
- **PaaS (App Service)**: solves much of this, but you are limited to the stacks and OS packages the platform offers.

### Core Concept

A **container** is a normal Linux process that the kernel isolates and limits. It gets its own view of the filesystem, process tree, network stack and hostname, and the kernel caps how much CPU and memory it may use. There is no guest OS and no hypervisor. That is why a container starts in milliseconds.

An **image** is the packaged filesystem plus metadata (which command to run, which env vars, which user) that a container starts from. Think of it as the compiled artifact. A container is a running instance of it, like a process is a running instance of an `.exe`.

```
        Virtual Machines                         Containers
 ┌─────────┐ ┌─────────┐ ┌─────────┐     ┌─────────┐ ┌─────────┐ ┌─────────┐
 │  App A  │ │  App B  │ │  App C  │     │  App A  │ │  App B  │ │  App C  │
 │  Libs   │ │  Libs   │ │  Libs   │     │  Libs   │ │  Libs   │ │  Libs   │
 │Guest OS │ │Guest OS │ │Guest OS │     └────┬────┘ └────┬────┘ └────┬────┘
 └────┬────┘ └────┬────┘ └────┬────┘          └─────── shared ────────┘
 ┌────┴───────────┴───────────┴────┐     ┌─────────────────────────────────┐
 │           Hypervisor             │     │   Container runtime (Docker)    │
 ├──────────────────────────────────┤     ├─────────────────────────────────┤
 │            Host OS               │     │   Host OS (one Linux kernel)    │
 └──────────────────────────────────┘     └─────────────────────────────────┘
```

| Aspect           | VM                          | Container                               |
| ---------------- | --------------------------- | --------------------------------------- |
| Isolation unit   | Hardware (virtualised)      | Kernel namespaces + cgroups             |
| Startup          | Tens of seconds to minutes  | Milliseconds to seconds                 |
| Size             | GBs                         | MBs to a few hundred MBs                |
| Kernel           | Own kernel                  | **Shares the host kernel**              |
| Security boundary| Strong                      | Weaker by default; must be hardened     |

### Key Consequences

1. **Containers share the host kernel.** A Linux container needs a Linux kernel. On Windows and macOS, Docker Desktop runs a small Linux VM (WSL 2 on Windows) and your containers run inside it.
2. **Isolation is a configuration, not a guarantee.** A badly configured container (root user, privileged mode, mounted Docker socket) can take over the host. See [section 20](#20-container-security-hardening).
3. **The image is the unit of deployment.** The same image digest goes to dev, test and prod. Only configuration changes.

---

## 2. How Docker Actually Works

### The Problem

"Docker" means several different things: a CLI, a daemon, an image format, a company, a desktop app. When Kubernetes "removed Docker" in v1.24, many people thought their images would stop working. They did not, and understanding why is the point of this section.

### The Component Stack

```
 docker CLI  (docker build / run / ps)
     │  REST API over unix:///var/run/docker.sock
     ▼
 dockerd  (Docker Engine: API, builds via BuildKit, networks, volumes)
     │  gRPC
     ▼
 containerd  (image pull/store, snapshots, container lifecycle)
     │
     ▼
 containerd-shim-runc-v2  (one per container; keeps it alive if containerd restarts)
     │
     ▼
 runc  (OCI runtime: sets up namespaces + cgroups, then exec's your process, then exits)
     │
     ▼
 your process (dotnet OrderService.Api.dll)
```

In Kubernetes, the **kubelet** talks to **containerd** directly through the Container Runtime Interface (CRI). `dockerd` is not involved. Images built with Docker are **OCI images**, a vendor-neutral standard, so they run unchanged on containerd, CRI-O, Podman, Azure Container Apps or AKS.

### The Standards

| Standard              | What it defines                                            |
| --------------------- | ---------------------------------------------------------- |
| OCI Image Spec        | Image layout: manifest, config JSON, layer tarballs        |
| OCI Runtime Spec      | How to run a container from a filesystem bundle (`runc`)   |
| OCI Distribution Spec | Registry HTTP API for push/pull (ACR, Docker Hub, GHCR)    |

### Docker Desktop, Docker Engine and Alternatives

- **Docker Engine**: the open-source daemon on Linux. This is what CI agents and servers run.
- **Docker Desktop**: a GUI plus a managed Linux VM for Windows/macOS. Paid subscription required for larger companies (check your organisation's licence).
- **Alternatives**: Podman (daemonless, rootless by default, CLI compatible with `alias docker=podman`), Rancher Desktop, Colima (macOS). All produce and run OCI images.

### Interview Angle

> "Kubernetes removed dockershim, not Docker images. Docker builds OCI images; Kubernetes runs them with containerd through CRI. Docker Engine itself uses containerd under the hood, so the runtime path is the same minus the dockerd layer."

---

## 3. Installing and First Commands

### Install

- **Windows**: Docker Desktop with the WSL 2 backend. Keep your source code inside the WSL filesystem (`\\wsl$\Ubuntu\home\...`), not on `C:\`. Bind mounts from `C:\` cross a VM boundary and are many times slower.
- **macOS**: Docker Desktop, OrbStack or Colima.
- **Linux**: install Docker Engine from Docker's apt/dnf repository, then add yourself to the `docker` group (`sudo usermod -aG docker $USER`). Note that membership of the `docker` group is effectively root on that machine.

Verify:

```bash
docker version          # client and server versions; server missing = daemon not running
docker info             # storage driver, cgroup version, number of containers/images
docker run --rm hello-world
```

### The First Ten Commands

```bash
# Run nginx in the background, map host port 8080 to container port 80
docker run -d --name web -p 8080:80 nginx:1.27

# List running containers (add -a to include stopped ones)
docker ps
docker ps -a

# Stream logs (stdout/stderr of the main process)
docker logs -f web

# Open a shell inside the running container
docker exec -it web sh

# Inspect full configuration and state as JSON
docker inspect web
docker inspect -f '{{.State.Status}} {{.NetworkSettings.IPAddress}}' web

# Live resource usage
docker stats web

# Stop (SIGTERM, then SIGKILL after 10s) and remove
docker stop web
docker rm web

# Images on this machine
docker images
docker rmi nginx:1.27
```

Try a throwaway .NET SDK and Node environment without installing anything:

```bash
docker run --rm -it mcr.microsoft.com/dotnet/sdk:10.0 dotnet --info
docker run --rm -it node:24-slim node -e "console.log(process.versions)"
```

`--rm` deletes the container when it exits. `-it` gives you an interactive terminal.

### Container Lifecycle

```
            docker create          docker start
  image ───────────────▶ created ─────────────▶ running ◀──┐
                                                  │   │      │ docker unpause
                                    docker stop / │   │ docker pause
                               process exits      │   ▼      │
                                                  │ paused ──┘
                                                  ▼
                                               exited ──docker rm──▶ (gone)
                                                  │
                                                  └── docker start ──▶ running
```

`docker run` = `docker create` + `docker start`. A stopped container still holds its writable layer on disk until you remove it.

### Housekeeping

```bash
docker system df                 # disk used by images, containers, volumes, build cache
docker container prune           # remove stopped containers
docker image prune -a            # remove images not used by any container
docker builder prune             # clear build cache
docker system prune -a --volumes # nuclear option: everything unused, including volumes
```

### Gotchas

- **A container lives only as long as its main process.** `docker run ubuntu` exits immediately because `bash` has no terminal and ends. This is not a crash.
- **`docker stop` waits 10 seconds by default**, then kills. If your app needs longer to drain, use `docker stop -t 30`.
- **Port conflicts**: `Bind for 0.0.0.0:8080 failed: port is already allocated` means something on the host (often another container) already uses that port.

---

## 4. Images, Layers, Tags and Digests

### Core Concept

An image is an ordered stack of **read-only layers** plus a JSON **config** (entrypoint, env, user, exposed ports). Each filesystem-changing Dockerfile instruction (`RUN`, `COPY`, `ADD`) creates a new layer containing only the files it added, changed or deleted. When a container starts, a thin **writable layer** is put on top.

```
  ┌──────────────────────────────────┐  ← container writable layer (lost when container is removed)
  ├──────────────────────────────────┤
  │ COPY /app/publish  (12 MB)       │  ← your app, changes every build
  ├──────────────────────────────────┤
  │ ASP.NET Core runtime (~40 MB)    │  ← shared by every .NET app on the host
  ├──────────────────────────────────┤
  │ .NET runtime (~70 MB)            │
  ├──────────────────────────────────┤
  │ Ubuntu base (~30 MB)             │
  └──────────────────────────────────┘
```

Layers are **content-addressed** (identified by the SHA-256 of their content), so ten images built on the same base share that base on disk and in the registry. Pushing a new version of your API only uploads the changed top layer.

### Inspecting Layers

```bash
docker history mcr.microsoft.com/dotnet/aspnet:10.0
docker image inspect mcr.microsoft.com/dotnet/aspnet:10.0 --format '{{json .Config}}'

# A great third-party tool for exploring what each layer contains
# https://github.com/wagoodman/dive
dive myregistry.azurecr.io/order-api:1.4.2
```

### Image References

```
myregistry.azurecr.io/team/order-api:1.4.2@sha256:9f86d08...
└──────── registry ──┘└─ repository ─┘└tag┘ └──── digest ────┘
```

- **Registry**: defaults to Docker Hub (`docker.io`) if omitted. `nginx` really means `docker.io/library/nginx:latest`.
- **Tag**: a **mutable** human-friendly pointer. Anyone with push rights can move `1.4.2` to different content.
- **Digest**: the **immutable** SHA-256 of the image manifest. The same digest is guaranteed to be the same bytes.

```bash
# See the digest of a pulled image
docker images --digests
docker buildx imagetools inspect node:24-slim

# Pin by digest (reproducible; tools like Renovate/Dependabot keep these updated)
FROM node:24-slim@sha256:<digest>
```

### Multi-Platform Images

A tag like `node:24-slim` usually points to an **image index** (manifest list) that contains one manifest per platform (`linux/amd64`, `linux/arm64`, ...). Docker picks the one matching your machine. This matters on Apple Silicon and Azure Arm VMs. See [section 22](#22-multi-architecture-images).

### Tagging Strategy

| Tag                      | Use                                                           |
| ------------------------ | ------------------------------------------------------------- |
| `latest`                 | Never deploy it. It is just a default name, not "newest".     |
| `1.4.2` (semver)         | Release identity, for humans                                  |
| `git-3f2c1ab` (commit)   | Traceability back to source; ideal for CI                     |
| `main-20261030.4`        | Build number style, sortable                                  |
| `@sha256:...`            | What Kubernetes should ideally deploy (immutable)             |

### Gotchas

- **Deleting a file in a later layer does not shrink the image.** The file still exists in the earlier layer. `RUN apt-get install ... && rm -rf /var/lib/apt/lists/*` must be in the **same** `RUN`.
- **Secrets copied in one layer and deleted in the next are still extractable** with `docker save`. Use build secrets ([section 10](#10-build-cache-and-buildkit)).

---

## 5. Writing Your First Dockerfile

### A Naive Node.js Example

```js
// server.js
const http = require("node:http");
const port = Number(process.env.PORT ?? 3000);

http
  .createServer((req, res) => {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ ok: true, host: process.env.HOSTNAME }));
  })
  .listen(port, () => console.log(`listening on ${port}`));
```

```dockerfile
# Dockerfile (naive version, works but has problems)
FROM node:24
WORKDIR /app
COPY . .
RUN npm install
CMD npm start
```

```bash
docker build -t hello-node:dev .
docker run --rm -p 3000:3000 hello-node:dev
curl localhost:3000
```

Problems with this version, all fixed later:

1. `node:24` is around 1 GB. Use `node:24-slim` ([section 11](#11-choosing-base-images)).
2. `COPY . .` before `npm install` means **every code change reinstalls all packages** ([section 10](#10-build-cache-and-buildkit)).
3. `COPY . .` also copies `node_modules`, `.git` and `.env` from your machine. Add a `.dockerignore`.
4. `npm install` is not reproducible. Use `npm ci` with the lockfile.
5. Runs as **root**.
6. `CMD npm start` is shell form. `npm` becomes PID 1 under `/bin/sh` and **SIGTERM never reaches Node** ([section 16](#16-process-lifecycle-pid-1-signals-graceful-shutdown)).

### The Improved Version

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production

# 1. Dependencies first: this layer is cached until package*.json changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# 2. Then source code
COPY . .

# 3. Drop root; the official node image ships a "node" user (UID 1000)
USER node
EXPOSE 3000

# 4. Exec form: node is PID 1 and receives signals directly
CMD ["node", "server.js"]
```

```gitignore
# .dockerignore
node_modules
npm-debug.log
.git
.env*
Dockerfile*
docker-compose*.yml
**/bin
**/obj
coverage
```

### Dockerfile Instruction Reference

| Instruction   | Purpose                                                    | Notes                                                       |
| ------------- | ---------------------------------------------------------- | ----------------------------------------------------------- |
| `FROM`        | Base image; starts a build stage                           | `FROM x AS name` names a stage                              |
| `WORKDIR`     | Sets and creates the working directory                     | Prefer over `RUN cd ...`                                    |
| `COPY`        | Copy files from build context or another stage             | `--from=stage`, `--chown=uid:gid`, `--chmod=755`            |
| `ADD`         | Like COPY, plus URL download and tar auto-extraction       | Use COPY unless you need those features                     |
| `RUN`         | Execute a command at **build** time, creates a layer       | Chain with `&&`; BuildKit adds `--mount`                    |
| `ENV`         | Env var at build time **and** runtime                      | Persisted in the image; visible in `docker inspect`        |
| `ARG`         | Variable at **build time only**                            | `--build-arg`; still visible in image history, never secrets|
| `USER`        | User for subsequent RUN/CMD/ENTRYPOINT                     | Use a numeric UID for Kubernetes `runAsNonRoot` checks      |
| `EXPOSE`      | **Documentation** of the listening port                    | Does not publish anything                                   |
| `ENTRYPOINT`  | The executable that always runs                            |                                                             |
| `CMD`         | Default arguments (or default command)                     | Overridden by args to `docker run image <args>`             |
| `HEALTHCHECK` | Command Docker runs to judge health                        | **Ignored by Kubernetes**                                   |
| `LABEL`       | Metadata                                                   | Use OCI keys: `org.opencontainers.image.source`             |
| `STOPSIGNAL`  | Signal sent by `docker stop`                               | Default `SIGTERM`                                           |
| `SHELL`       | Change the default shell for shell-form commands           | Mostly used on Windows images                               |

### Shell Form vs Exec Form

```dockerfile
# Shell form: runs as  /bin/sh -c "node server.js"
#   - sh is PID 1, node is a child, signals are NOT forwarded
#   - env var expansion works ($PORT)
CMD node server.js

# Exec form (JSON array): runs node directly as PID 1
#   - signals delivered to node
#   - no shell, so no $VAR expansion
CMD ["node", "server.js"]
```

Use exec form for `CMD` and `ENTRYPOINT` unless you have a specific reason not to.

### ENTRYPOINT vs CMD

| Dockerfile                                              | `docker run img`            | `docker run img --verbose`     |
| ------------------------------------------------------- | --------------------------- | ------------------------------ |
| `CMD ["dotnet","App.dll"]`                              | `dotnet App.dll`            | `--verbose` (replaces CMD!)    |
| `ENTRYPOINT ["dotnet","App.dll"]`                       | `dotnet App.dll`            | `dotnet App.dll --verbose`     |
| `ENTRYPOINT ["dotnet","App.dll"]` + `CMD ["--port","80"]` | `dotnet App.dll --port 80` | `dotnet App.dll --verbose`     |

Rule of thumb: `ENTRYPOINT` for "what this image is", `CMD` for "default arguments". Override the entrypoint for debugging with `docker run --entrypoint sh -it img`.

> In Kubernetes, `command:` overrides `ENTRYPOINT` and `args:` overrides `CMD`. The naming is confusing, so memorise it.

### A Naive .NET Example

```dockerfile
# Works, but ships the 800 MB SDK to production. Fixed in section 9.
FROM mcr.microsoft.com/dotnet/sdk:10.0
WORKDIR /src
COPY . .
RUN dotnet publish src/OrderService.Api -c Release -o /app
WORKDIR /app
ENTRYPOINT ["dotnet", "OrderService.Api.dll"]
```

Since .NET 8, ASP.NET Core images listen on **port 8080** by default (`ASPNETCORE_HTTP_PORTS=8080`), not 80, so they can run as non-root.

```bash
docker build -t order-api:dev .
docker run --rm -p 5000:8080 order-api:dev
```

### Build Context

`docker build -t x .` sends the directory `.` (the **build context**) to the builder. `COPY` can only see files inside it. A huge context (because of `node_modules`, `bin/obj`, test data) slows every build. `.dockerignore` controls what is sent.

```bash
# Use a Dockerfile that lives elsewhere, with the repo root as context
docker build -f src/OrderService.Api/Dockerfile -t order-api:dev .
```

---

## 6. Container Networking Basics

### Core Concept

Each container gets its own **network namespace**: its own interfaces, IP address, routing table and `localhost`. `localhost` inside a container is the container itself, not your machine. This is the single most common beginner confusion.

### Network Drivers

| Driver       | What it does                                                            | Typical use                        |
| ------------ | ----------------------------------------------------------------------- | ---------------------------------- |
| `bridge`     | Private virtual network on the host with NAT to the outside (default)   | Single-host apps                   |
| user-defined bridge | Same, plus **built-in DNS by container name**                    | Always prefer this over default    |
| `host`       | No isolation; container uses the host network stack directly            | Max performance, Linux only        |
| `none`       | Only loopback                                                           | Batch jobs with no network         |
| `overlay`    | Spans multiple hosts (Docker Swarm)                                     | Rare now; Kubernetes uses CNI      |
| `macvlan`    | Container gets its own MAC/IP on the physical network                   | Legacy integrations                |

### Port Publishing

```
   host:5000  ──NAT (iptables)──▶  container 172.18.0.5:8080
```

```bash
docker run -p 5000:8080 order-api          # all host interfaces (0.0.0.0) - visible on your LAN!
docker run -p 127.0.0.1:5000:8080 order-api # only localhost on the host
docker run -P order-api                    # random host ports for every EXPOSEd port
docker port <container>                    # show mappings
```

### Container-to-Container Communication

```bash
docker network create shop-net

docker run -d --name redis    --network shop-net redis:7-alpine
docker run -d --name order-api --network shop-net \
  -e ConnectionStrings__Redis=redis:6379 \
  order-api:dev

# Inside order-api, "redis" resolves via Docker's embedded DNS (127.0.0.11)
docker exec -it order-api getent hosts redis
```

Containers on the **default** `bridge` network cannot resolve each other by name. Always create a network (Compose does this for you automatically).

Note that container-to-container traffic uses the **container port** (`redis:6379`), not a published host port. Publishing (`-p`) is only for traffic coming from outside Docker.

### Reaching the Host From a Container

```bash
# Docker Desktop: works out of the box
curl http://host.docker.internal:5001

# Linux Docker Engine: add the mapping explicitly
docker run --add-host=host.docker.internal:host-gateway ...
```

Useful when the API runs in a container but you are debugging a dependency in Visual Studio on the host.

### Gotchas

- **App binds to 127.0.0.1 inside the container** → unreachable even with `-p`. The app must listen on `0.0.0.0`. ASP.NET Core containers do this by default (`ASPNETCORE_HTTP_PORTS`). For Node use `server.listen(port, "0.0.0.0")` or omit the host. Vite/webpack dev servers need `--host 0.0.0.0`.
- **Docker on Linux edits iptables directly**, so published ports **bypass `ufw`/`firewalld` rules**. A database published with `-p 1433:1433` on a cloud VM is open to the internet even if ufw says otherwise. Bind to `127.0.0.1` or don't publish.
- **Container IPs change on restart.** Never hardcode them; use names.

---

## 7. Storage: Volumes, Bind Mounts and tmpfs

### The Problem

The container's writable layer disappears when the container is removed. Your SQL Server container's data is gone after `docker rm`. Also, writing heavily to the writable layer is slow (copy-on-write).

### Three Mount Types

```
                       ┌────────────────────── container ──────────────────────┐
                       │   /var/opt/mssql   /src      /tmp                       │
                       └──────┬───────────────┬─────────┬────────────────────────┘
                              │               │         │
          Volume ─────────────┘               │         └──── tmpfs (RAM only, never on disk)
  /var/lib/docker/volumes/sqldata             │
  (managed by Docker)                Bind mount ─── /home/me/code/order-api (any host path)
```

| Type        | Lives in                          | Use for                                   | Avoid for                       |
| ----------- | --------------------------------- | ----------------------------------------- | ------------------------------- |
| Volume      | Docker-managed area               | Database data, persistent state           | Source code during development  |
| Bind mount  | Any host path you choose          | Source code (hot reload), config files    | Production                      |
| tmpfs       | Memory                            | Scratch files, secrets, read-only rootfs  | Large data                      |

```bash
# Named volume for SQL Server data
docker volume create sqldata
docker run -d --name sql \
  -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD='Your_Strong_Passw0rd' \
  -v sqldata:/var/opt/mssql \
  -p 127.0.0.1:1433:1433 \
  mcr.microsoft.com/mssql/server:2022-latest

# Bind mount source code (the long --mount syntax is more explicit)
docker run --rm -it \
  --mount type=bind,source="$(pwd)",target=/src \
  -w /src mcr.microsoft.com/dotnet/sdk:10.0 dotnet test

# Read-only bind mount for config
docker run -v "$(pwd)/appsettings.Local.json:/app/appsettings.Local.json:ro" order-api

# tmpfs
docker run --tmpfs /tmp:rw,size=64m order-api
```

### Backing Up a Volume

```bash
docker run --rm \
  -v sqldata:/data:ro \
  -v "$(pwd)":/backup \
  alpine tar czf /backup/sqldata-$(date +%F).tgz -C /data .
```

### Gotchas

- **Permission errors with bind mounts on Linux.** The container runs as UID 1654 (`app` in .NET images) or 1000 (`node`), but the host folder is owned by your UID. Either match UIDs (`--user $(id -u):$(id -g)`) or fix ownership.
- **An empty named volume is pre-populated** with the image content at that path on first use. A bind mount is not; it **hides** whatever the image had there. Bind-mounting over `/app` in a Node image hides `node_modules`. Common fix: add an anonymous volume for `/app/node_modules`.
- **`docker compose down -v` deletes named volumes.** Know which one you are typing.
- In Kubernetes, volumes become **PersistentVolumeClaims** backed by Azure Disk or Azure Files ([section 29](#29-docker-to-kubernetes-concept-map)).

---

## 8. Configuration and Environment Variables

### The Principle

Build the image **once**, then promote the same digest through dev, test and prod. Everything that differs between environments is supplied at **runtime**: environment variables, mounted files, or a configuration service. This is factor III of the Twelve-Factor App.

### Passing Configuration

```bash
docker run -e ASPNETCORE_ENVIRONMENT=Staging -e Features__NewCheckout=true order-api
docker run --env-file ./config/staging.env order-api
```

```bash
# staging.env  (one KEY=VALUE per line, no quotes needed, no "export")
ASPNETCORE_ENVIRONMENT=Staging
ConnectionStrings__OrdersDb=Server=sql;Database=Orders;User Id=app;Password=...;TrustServerCertificate=true
Logging__LogLevel__Default=Information
```

### The .NET Double-Underscore Convention

.NET's configuration system maps `__` (double underscore) to the `:` section separator, because `:` is not valid in env var names on Linux. Your existing `appsettings.json` keeps working:

```json
{
  "ConnectionStrings": { "OrdersDb": "..." },
  "Redis": { "Endpoint": "localhost:6379", "Database": 0 }
}
```

```bash
-e ConnectionStrings__OrdersDb="Server=sql;..."
-e Redis__Endpoint=redis:6379
-e Redis__Database=2
```

Arrays use indexes: `AllowedOrigins__0=https://a.com`, `AllowedOrigins__1=https://b.com`.

This is exactly the same mechanism App Service uses for App Settings, so the mental model carries over directly.

### ARG vs ENV

```dockerfile
ARG BUILD_VERSION=0.0.0-local          # build-time only
ENV APP_VERSION=${BUILD_VERSION}       # baked into the image, visible at runtime

LABEL org.opencontainers.image.version=${BUILD_VERSION}
```

```bash
docker build --build-arg BUILD_VERSION=1.4.2 -t order-api:1.4.2 .
```

### Never Bake Secrets Into Images

```dockerfile
# WRONG: visible to anyone who can pull the image
ENV ConnectionStrings__OrdersDb="Server=prod;Password=hunter2"
ARG NPM_TOKEN
```

Both `ENV` and `ARG` values are stored in image metadata/history. Correct options, in order of preference for Azure:

1. **Managed Identity**: no secret at all. `DefaultAzureCredential` talks to Azure SQL, Service Bus, Storage and Key Vault with a token. Works in ACA and AKS (Workload Identity).
2. **Runtime-injected secrets**: env vars or files from Key Vault (ACA secrets, AKS Secrets Store CSI driver).
3. **Build secrets** for build-time needs only (private NuGet/npm feeds): `RUN --mount=type=secret` ([section 10](#10-build-cache-and-buildkit)).

### Reading Secrets From Files

Many platforms mount secrets as files. .NET supports this with the key-per-file provider:

```csharp
// Each file name is a key, file content is the value.
// /run/secrets/ConnectionStrings__OrdersDb -> ConnectionStrings:OrdersDb
builder.Configuration.AddKeyPerFile(directoryPath: "/run/secrets", optional: true);
```

### Frontend Config Is Different

A React/Vite SPA's `import.meta.env.VITE_API_URL` is replaced with a literal string **at build time**. That breaks "build once, deploy many". The fix (runtime `config.js` generated when the container starts) is shown in [section 9](#9-multi-stage-builds-for-net-node-and-spas).

---

# Part II: Building Real Applications (Intermediate)

## 9. Multi-Stage Builds for .NET, Node and SPAs

### The Problem

To compile you need the SDK, compilers, dev dependencies and source code. To run you need only the runtime and the compiled output. Shipping the build toolchain makes the image 5 to 10 times larger, slower to pull, and gives an attacker a compiler and package manager to work with.

### Core Concept

A Dockerfile can have several `FROM` lines. Each starts a **stage**. Later stages copy just the artifacts they need from earlier ones with `COPY --from=<stage>`. Only the final stage (or the one chosen with `--target`) ends up in the image.

```
 ┌───────────── build stage (sdk:10.0, ~900 MB) ─────────────┐
 │  restore → build → test → publish  →  /app/publish        │
 └───────────────────────────────┬───────────────────────────┘
                                 │ COPY --from=build
 ┌───────────── final stage (aspnet chiseled, ~120 MB) ──────▼┐
 │  /app/OrderService.Api.dll + dependencies                  │
 └────────────────────────────────────────────────────────────┘
```

### Production .NET Dockerfile

Repository layout:

```
OrderService.sln
Directory.Build.props
Directory.Packages.props        # central package management
NuGet.config
src/
  OrderService.Api/OrderService.Api.csproj
  OrderService.Application/OrderService.Application.csproj
  OrderService.Domain/OrderService.Domain.csproj
  OrderService.Infrastructure/OrderService.Infrastructure.csproj
tests/
  OrderService.UnitTests/OrderService.UnitTests.csproj
```

```dockerfile
# syntax=docker/dockerfile:1
ARG DOTNET_VERSION=10.0

############################
# Stage 1: restore (cached until a project file changes)
############################
FROM mcr.microsoft.com/dotnet/sdk:${DOTNET_VERSION} AS restore
WORKDIR /src

# Copy only the files that affect restore. If these files don't exist in your repo,
# remove them from this list, because COPY fails on a missing source.
COPY Directory.Build.props Directory.Packages.props NuGet.config ./
COPY src/OrderService.Api/*.csproj            src/OrderService.Api/
COPY src/OrderService.Application/*.csproj    src/OrderService.Application/
COPY src/OrderService.Domain/*.csproj         src/OrderService.Domain/
COPY src/OrderService.Infrastructure/*.csproj src/OrderService.Infrastructure/
COPY tests/OrderService.UnitTests/*.csproj    tests/OrderService.UnitTests/

RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore src/OrderService.Api/OrderService.Api.csproj && \
    dotnet restore tests/OrderService.UnitTests/OrderService.UnitTests.csproj

############################
# Stage 2: build + test
############################
FROM restore AS build
COPY . .
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet build src/OrderService.Api/OrderService.Api.csproj -c Release --no-restore

FROM build AS test
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet test tests/OrderService.UnitTests/OrderService.UnitTests.csproj \
      -c Release --no-restore --logger "trx;LogFileName=results.trx" \
      --results-directory /testresults

############################
# Stage 3: publish
############################
FROM build AS publish
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish src/OrderService.Api/OrderService.Api.csproj \
      -c Release -o /app/publish --no-build /p:UseAppHost=false

############################
# Stage 4: runtime (no SDK, no shell, non-root by default)
############################
FROM mcr.microsoft.com/dotnet/aspnet:${DOTNET_VERSION}-noble-chiseled AS final
WORKDIR /app

ARG BUILD_VERSION=0.0.0-local
LABEL org.opencontainers.image.source="https://github.com/contoso/order-service" \
      org.opencontainers.image.version="${BUILD_VERSION}"
ENV APP_VERSION=${BUILD_VERSION}

COPY --from=publish /app/publish .

# Chiseled images already run as the non-root "app" user (UID 1654).
# Stating it explicitly documents intent and helps Kubernetes runAsNonRoot checks.
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderService.Api.dll"]
```

```bash
# Normal build: produces the "final" stage (last stage in the file)
docker build -t order-api:dev .

# Run only up to the tests (fails the build if tests fail)
docker build --target test -t order-api:test .

# Extract test results out of the build to the host
docker build --target test --output type=local,dest=./testresults .
```

Wait, why does `docker build .` not run the `test` stage? With BuildKit, **stages the target doesn't depend on are skipped**. `final` depends on `publish` → `build` → `restore`. `test` is not in that chain, so it only runs when targeted. Run tests explicitly in CI.

Why copy `*.csproj` files first? Docker caches each layer. `dotnet restore` only re-runs when a project file changes, not when you edit a `.cs` file. On a typical solution this turns a 90-second build into a 10-second one.

### Production Node.js Dockerfile (TypeScript API or worker)

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-slim AS base
WORKDIR /app

############################
# Production dependencies only
############################
FROM base AS prod-deps
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

############################
# Build (needs devDependencies like typescript)
############################
FROM base AS build
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

############################
# Runtime
############################
FROM base AS final
ENV NODE_ENV=production
COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=build     /app/dist         ./dist
COPY package.json ./

# Files stay owned by root (read-only for the app), process runs as "node"
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Notes:

- `NODE_ENV=production` is set only in the final stage. If it were set in `base`, `npm ci` in the build stage would **silently skip devDependencies** and `tsc` would be missing.
- Code is deliberately **not** `--chown`ed to `node`. A compromised process cannot modify its own code.
- Native modules (`bcrypt`, `sharp`) compile against glibc in `-slim` images. Building on Alpine (musl) then running on Debian, or the reverse, breaks them. Keep build and runtime on the same base family.

### React/Vite SPA Served by nginx, With Runtime Config

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

# nginx-unprivileged runs as UID 101 and listens on 8080 instead of 80
FROM nginxinc/nginx-unprivileged:1.27-alpine AS final
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --chmod=0755 docker/40-runtime-config.sh /docker-entrypoint.d/40-runtime-config.sh
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

```nginx
# nginx.conf
server {
    listen 8080;
    root /usr/share/nginx/html;

    # Generated at container start; served from /tmp so the rootfs can be read-only
    location = /config.js {
        alias /tmp/config.js;
        add_header Cache-Control "no-store";
    }

    # Hashed assets can be cached forever
    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Client-side routing fallback
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

```sh
#!/bin/sh
# docker/40-runtime-config.sh
# The nginx image runs every executable script in /docker-entrypoint.d/ before starting nginx.
set -eu
cat > /tmp/config.js <<EOF
window.__APP_CONFIG__ = {
  apiBaseUrl: "${API_BASE_URL:-/api}",
  appInsightsConnectionString: "${APPINSIGHTS_CONNECTION_STRING:-}"
};
EOF
```

```html
<!-- index.html: load before the app bundle -->
<script src="/config.js"></script>
```

```ts
// src/config.ts
export const config = (window as any).__APP_CONFIG__ as {
  apiBaseUrl: string;
  appInsightsConnectionString: string;
};
```

Now one image works in every environment:

```bash
docker run -p 8081:8080 -e API_BASE_URL=https://api.staging.contoso.com web:1.4.2
```

### Gotchas

- **`COPY . .` in the build stage invalidates the cache on any file change**, including README edits. Keep `.dockerignore` tight.
- **Each stage starts from a clean filesystem.** `ENV` from one stage does not carry into a stage that starts with a different `FROM`.
- **`--no-build` publish requires identical configuration** (`-c Release`) to the build step, or it fails to find outputs.

---

## 10. Build Cache and BuildKit

### How Caching Works

Docker walks the Dockerfile top to bottom. For each instruction it checks whether it has a cached layer for "same parent layer + same instruction + (for COPY/ADD) same file checksums". The **first miss invalidates every instruction after it**.

```
FROM sdk:10.0                        ✔ cached
COPY *.csproj ...                     ✔ cached (csproj unchanged)
RUN dotnet restore                    ✔ cached
COPY . .                              ✘ MISS (Program.cs changed)
RUN dotnet build                      ✘ re-run
RUN dotnet publish                    ✘ re-run
```

**Order instructions from least to most frequently changing.** OS packages → dependency manifests → restore → source → build.

`RUN` instructions are cached by their **text**, not their result. `RUN apt-get update` stays cached for months unless the line or a layer above it changes. Combine `update` and `install` in one `RUN`, and rebuild with `--pull --no-cache` periodically (CI nightly) to pick up base image patches.

```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates && \
    rm -rf /var/lib/apt/lists/*
```

### BuildKit Features Worth Knowing

BuildKit has been the default builder since Docker 23. Start Dockerfiles with `# syntax=docker/dockerfile:1` to get the latest stable Dockerfile frontend.

**1. Cache mounts**: persistent package caches across builds, not stored in the image.

```dockerfile
RUN --mount=type=cache,target=/root/.nuget/packages dotnet restore
RUN --mount=type=cache,target=/root/.npm npm ci
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends libgdiplus
```

**2. Secret mounts**: credentials available to one `RUN` only, never written to a layer. Typical use is a private Azure Artifacts NuGet or npm feed.

```dockerfile
# NuGet: pass a NuGet.config containing a PAT, used only during restore
RUN --mount=type=secret,id=nugetconfig \
    --mount=type=cache,target=/root/.nuget/packages \
    dotnet restore src/OrderService.Api/OrderService.Api.csproj \
      --configfile /run/secrets/nugetconfig
```

```dockerfile
# npm: .npmrc with an auth token
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

```bash
docker build \
  --secret id=nugetconfig,src=$HOME/.nuget/NuGet.Docker.config \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t order-api .

# Or from an env var (handy in CI)
docker build --secret id=npmrc,env=NPMRC_CONTENT .
```

**3. SSH mounts**: clone private Git repos using your agent without copying keys.

```dockerfile
RUN --mount=type=ssh git clone git@github.com:contoso/private-lib.git
```

```bash
docker build --ssh default .
```

**4. Bind mounts in RUN**: use files from the context without creating a layer.

```dockerfile
RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

**5. Heredocs** for inline scripts:

```dockerfile
RUN <<EOF
set -e
apt-get update
apt-get install -y --no-install-recommends tzdata
rm -rf /var/lib/apt/lists/*
EOF
```

### Remote Cache in CI

CI agents are often ephemeral, so the local cache is empty every run. Export the cache to a registry or GitHub Actions cache:

```bash
docker buildx build \
  --cache-from type=registry,ref=contoso.azurecr.io/order-api:buildcache \
  --cache-to   type=registry,ref=contoso.azurecr.io/order-api:buildcache,mode=max \
  -t contoso.azurecr.io/order-api:git-3f2c1ab \
  --push .
```

`mode=max` caches intermediate stages too (restore, build), not just the final image layers. That is what makes multi-stage builds fast in CI.

### Building Several Images Together: Bake

```hcl
# docker-bake.hcl
group "default" { targets = ["order-api", "notifier", "web"] }

variable "TAG" { default = "dev" }
variable "REGISTRY" { default = "contoso.azurecr.io" }

target "order-api" {
  context    = "."
  dockerfile = "src/OrderService.Api/Dockerfile"
  tags       = ["${REGISTRY}/order-api:${TAG}"]
  platforms  = ["linux/amd64", "linux/arm64"]
}
target "notifier" {
  context = "notifier"
  tags    = ["${REGISTRY}/notifier:${TAG}"]
}
target "web" {
  context = "web"
  tags    = ["${REGISTRY}/web:${TAG}"]
}
```

```bash
TAG=git-3f2c1ab docker buildx bake --push
```

### Linting Dockerfiles

```bash
# Built-in checks (Docker 27+)
docker build --check .

# Hadolint: best-practice rules, integrates with CI
docker run --rm -i hadolint/hadolint < Dockerfile
```

---

## 11. Choosing Base Images

### The Trade-off

Smaller base = fewer packages = fewer CVEs and faster pulls. But smaller also means no shell, no `curl`, sometimes no ICU or time zone data, and harder debugging.

| Family                | Example                                              | Shell | Pkg mgr | Approx size* | Notes                                       |
| --------------------- | ---------------------------------------------------- | ----- | ------- | ------------ | ------------------------------------------- |
| Full Debian/Ubuntu    | `node:24`, `dotnet/sdk:10.0`                         | Yes   | Yes     | 400 MB–1 GB  | Build stages only                           |
| Slim                  | `node:24-slim`, `dotnet/aspnet:10.0`                 | Yes   | Yes     | 80–250 MB    | Safe default                                |
| Alpine (musl libc)    | `node:24-alpine`, `dotnet/aspnet:10.0-alpine`        | Yes   | apk     | 50–120 MB    | musl differences: DNS, native modules, perf |
| Chiseled (Ubuntu)     | `dotnet/aspnet:10.0-noble-chiseled`                  | **No**| **No**  | ~110 MB      | Microsoft's recommendation for .NET         |
| Distroless (Google)   | `gcr.io/distroless/nodejs22-debian12`                | **No**| **No**  | ~120 MB      | Node/Java/static binaries                   |
| `scratch`             | `FROM scratch`                                       | No    | No      | 0 MB         | Static binaries (Go, Rust, .NET Native AOT with care) |

\* Sizes are rough and change between releases. Measure with `docker images`.

### .NET Image Variants

| Image                                   | Contains                                  | Use when                                   |
| --------------------------------------- | ----------------------------------------- | ------------------------------------------ |
| `mcr.microsoft.com/dotnet/sdk`          | Full SDK, CLI, MSBuild                    | Build stages, CI                           |
| `mcr.microsoft.com/dotnet/aspnet`       | .NET runtime + ASP.NET Core               | Web APIs, gRPC, Blazor Server              |
| `mcr.microsoft.com/dotnet/runtime`      | .NET runtime only                         | Console apps, workers without ASP.NET      |
| `mcr.microsoft.com/dotnet/runtime-deps` | Only native dependencies (libc, OpenSSL)  | Self-contained apps, **Native AOT**        |

Tag suffixes you will see: `-noble` (Ubuntu 24.04), `-alpine`, `-azurelinux3.0` (Microsoft's own distro, used across Azure), `-noble-chiseled`, `-noble-chiseled-extra` (chiseled **plus ICU and tzdata**).

### Chiseled Images: What You Lose

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled
```

- **No shell**: `docker exec -it x sh` fails. Use `docker debug` or an ephemeral debug container ([section 27](#27-troubleshooting-playbook)).
- **No ICU**: globalization invariant mode is on. `CultureInfo("de-DE")` formatting falls back to invariant behaviour. If you need real culture data, use `-noble-chiseled-extra`.
- **No tzdata**: `TimeZoneInfo.FindSystemTimeZoneById("Europe/Berlin")` throws. Use `-extra` or add the `TimeZoneConverter`/embedded data approach.
- **No curl** for `HEALTHCHECK`. See [section 18](#18-health-checks).

### Native AOT for Tiny .NET Images

For small APIs and workers that fit Native AOT's constraints (no runtime reflection-heavy libraries, minimal APIs, source-generated JSON):

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <InvariantGlobalization>true</InvariantGlobalization>
</PropertyGroup>
```

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0-noble-aot AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled
COPY --from=build /app/OrderService.Api /app/OrderService.Api
ENTRYPOINT ["/app/OrderService.Api"]
```

Result: tens of MB total, startup in milliseconds, lower memory. Great for scale-to-zero on Azure Container Apps. Trade-off: longer builds and library compatibility.

### Alpine Gotchas

- musl's DNS resolver historically handled `search` domains and TCP fallback differently; this has bitten Kubernetes users.
- Node native addons and some npm packages ship glibc prebuilds only.
- For .NET, Alpine is supported but chiseled usually gives a similar size with glibc compatibility.

### Recommendation

| Workload                    | Runtime base                                               |
| --------------------------- | ---------------------------------------------------------- |
| ASP.NET Core API            | `aspnet:<ver>-noble-chiseled` (or `-extra` if you need ICU/tz) |
| .NET worker / console       | `runtime:<ver>-noble-chiseled`                             |
| .NET Native AOT             | `runtime-deps:<ver>-noble-chiseled`                        |
| Node API / worker           | `node:<ver>-slim`, or distroless once your debugging story is solid |
| SPA static files            | `nginxinc/nginx-unprivileged:<ver>-alpine`                 |

---

## 12. Docker Compose for Local Environments

### The Problem

Running the full system locally means starting SQL Server, Redis, the Azure Storage emulator, the API, the worker and the SPA with the right networks, env vars and startup order. Doing that with `docker run` commands is error-prone. Compose describes the whole environment declaratively in one file.

Compose is the right tool for **local development, integration tests in CI and simple single-host deployments**. It is not an orchestrator for production clusters; that is Kubernetes' job. But a well-written compose file is the best first draft of your Kubernetes manifests ([section 30](#30-from-compose-to-kubernetes-manifests)).

### Full Example

```yaml
# compose.yaml   (the "version:" key is obsolete; don't add it)
name: shop

services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: ${SA_PASSWORD:?SA_PASSWORD must be set in .env}
    ports:
      - "127.0.0.1:1433:1433"
    volumes:
      - sqldata:/var/opt/mssql
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5

  azurite:
    image: mcr.microsoft.com/azure-storage/azurite
    command: ["azurite", "--blobHost", "0.0.0.0", "--queueHost", "0.0.0.0", "--skipApiVersionCheck"]
    ports:
      - "127.0.0.1:10000:10000"

  # One-shot job: apply EF Core migrations, then exit
  migrator:
    build:
      context: .
      dockerfile: src/OrderService.Api/Dockerfile
      target: migrator
    command: ["--connection", "Server=sqlserver;Database=Orders;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=true"]
    depends_on:
      sqlserver:
        condition: service_healthy

  order-api:
    build:
      context: .
      dockerfile: src/OrderService.Api/Dockerfile
      args:
        BUILD_VERSION: dev
    image: shop/order-api:dev
    environment:
      ASPNETCORE_ENVIRONMENT: Development
      ConnectionStrings__OrdersDb: "Server=sqlserver;Database=Orders;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=true"
      ConnectionStrings__Redis: "redis:6379"
      ConnectionStrings__Blobs: "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://azurite:10000/devstoreaccount1;"
      OTEL_EXPORTER_OTLP_ENDPOINT: "http://aspire-dashboard:18889"
      OTEL_SERVICE_NAME: order-api
    ports:
      - "127.0.0.1:5000:8080"
    depends_on:
      migrator:
        condition: service_completed_successfully
      redis:
        condition: service_healthy
    stop_grace_period: 30s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M

  notifier:
    build: ./notifier
    image: shop/notifier:dev
    environment:
      REDIS_URL: redis://redis:6379
      NODE_OPTIONS: --max-old-space-size=200
    depends_on:
      redis:
        condition: service_healthy
    init: true
    develop:
      watch:
        - action: sync+restart
          path: ./notifier/src
          target: /app/src
        - action: rebuild
          path: ./notifier/package.json

  web:
    build: ./web
    image: shop/web:dev
    environment:
      API_BASE_URL: http://localhost:5000
    ports:
      - "127.0.0.1:8081:8080"

  # Free OpenTelemetry dashboard for traces/logs/metrics locally
  aspire-dashboard:
    image: mcr.microsoft.com/dotnet/aspire-dashboard:latest
    profiles: ["observability"]
    ports:
      - "127.0.0.1:18888:18888"

volumes:
  sqldata:
  redisdata:
```

```bash
# .env  (read automatically by Compose for ${VAR} interpolation; git-ignore it)
SA_PASSWORD=Local_Dev_Passw0rd!
```

The `migrator` target is an EF Core migration bundle added to the API Dockerfile:

```dockerfile
FROM build AS migrator-build
RUN dotnet tool install --global dotnet-ef
ENV PATH="${PATH}:/root/.dotnet/tools"
RUN dotnet ef migrations bundle \
      --project src/OrderService.Infrastructure \
      --startup-project src/OrderService.Api \
      --self-contained -r linux-x64 \
      -o /app/efbundle

FROM mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled AS migrator
COPY --from=migrator-build /app/efbundle /app/efbundle
ENTRYPOINT ["/app/efbundle"]
```

This same "migrate as a separate one-shot container" pattern becomes a Kubernetes **Job** or **init container** later. Running migrations on API startup (`db.Database.Migrate()`) breaks as soon as you have several replicas starting at once.

> If the `migrator` stage is placed after `final` in the Dockerfile, remember that a plain `docker build .` builds the **last** stage. Either keep `final` last or always pass `--target`.

### Everyday Commands

```bash
docker compose up -d                   # build if needed, start everything
docker compose up -d --build order-api # rebuild one service
docker compose ps
docker compose logs -f order-api notifier
docker compose exec redis redis-cli monitor
docker compose run --rm migrator       # one-off run
docker compose --profile observability up -d
docker compose watch                   # file sync / rebuild on change
docker compose down                    # stop + remove containers and network
docker compose down -v                 # ...and named volumes (data loss!)
docker compose config                  # show the fully merged, interpolated model
```

### Startup Order: `depends_on` Is Not Enough

| Condition                            | Waits for                                       |
| ------------------------------------ | ----------------------------------------------- |
| `service_started` (default)          | Container started (app may not be ready)        |
| `service_healthy`                    | Dependency's healthcheck passes                 |
| `service_completed_successfully`     | Dependency exited with code 0 (jobs)            |

Even with `service_healthy`, **your app must still retry connections**. Dependencies restart, networks blip, and Kubernetes has no `depends_on` at all. Use `EnableRetryOnFailure()` in EF Core, Polly / `Microsoft.Extensions.Http.Resilience` for HTTP, and reconnect logic in Redis clients.

### Override Files and Multiple Environments

```
compose.yaml              # base: shared by everyone
compose.override.yaml     # auto-loaded: local dev tweaks (bind mounts, debug ports)
compose.ci.yaml           # CI integration tests
```

```yaml
# compose.override.yaml
services:
  order-api:
    environment:
      Logging__LogLevel__Default: Debug
    ports:
      - "127.0.0.1:5001:5001"
```

```bash
docker compose -f compose.yaml -f compose.ci.yaml up --abort-on-container-exit --exit-code-from tests
```

### Integration Tests in CI With Compose

```yaml
# compose.ci.yaml
services:
  tests:
    build:
      context: .
      dockerfile: src/OrderService.Api/Dockerfile
      target: build
    command: ["dotnet", "test", "tests/OrderService.IntegrationTests", "-c", "Release", "--no-restore"]
    environment:
      ConnectionStrings__OrdersDb: "Server=sqlserver;Database=OrdersTest;User Id=sa;Password=${SA_PASSWORD};TrustServerCertificate=true"
    depends_on:
      sqlserver:
        condition: service_healthy
```

For tests owned by the test code itself, **Testcontainers for .NET** is often nicer: each test class starts its own disposable SQL Server/Redis container.

```csharp
public sealed class OrdersDbFixture : IAsyncLifetime
{
    private readonly MsSqlContainer _sql = new MsSqlBuilder()
        .WithImage("mcr.microsoft.com/mssql/server:2022-latest")
        .Build();

    public string ConnectionString => _sql.GetConnectionString();

    public Task InitializeAsync() => _sql.StartAsync();
    public Task DisposeAsync() => _sql.DisposeAsync().AsTask();
}
```

### Where .NET Aspire Fits

Aspire (formerly .NET Aspire) is a C#-first alternative to Compose for local orchestration: you describe services and dependencies in an `AppHost` project, get service discovery, connection strings and an OpenTelemetry dashboard for free, and can generate deployment artifacts for Azure Container Apps or Kubernetes. It does not replace understanding Docker; it generates and runs containers for you. Learn Compose first, then decide whether Aspire's opinions fit your team.

---

## 13. Developer Workflow: Hot Reload, Debugging, Dev Containers

### Option A: Run Dependencies in Docker, App on the Host

The most productive setup for many .NET developers: SQL Server, Redis and Azurite in Compose, the API in Visual Studio / Rider / `dotnet watch` on the host, pointing to `localhost:1433`. Full debugger, hot reload, no container friction. Containerise the app itself in CI and for integration tests.

```bash
docker compose up -d sqlserver redis azurite
dotnet watch --project src/OrderService.Api
```

### Option B: App in a Container With Hot Reload

**.NET** with `dotnet watch` and a bind mount:

```yaml
# compose.override.yaml
services:
  order-api:
    image: mcr.microsoft.com/dotnet/sdk:10.0
    working_dir: /src
    command: ["dotnet", "watch", "--project", "src/OrderService.Api", "run", "--no-launch-profile"]
    environment:
      DOTNET_USE_POLLING_FILE_WATCHER: "true"
      ASPNETCORE_HTTP_PORTS: "8080"
    volumes:
      - .:/src
      - nuget-cache:/root/.nuget/packages
      # keep container-built bin/obj separate from the host's
      - /src/src/OrderService.Api/bin
      - /src/src/OrderService.Api/obj

volumes:
  nuget-cache:
```

**Node** with `compose watch` (no bind mount; Compose syncs changed files into the container):

```yaml
services:
  notifier:
    build:
      context: ./notifier
      target: build
    command: ["npx", "tsx", "watch", "src/index.ts"]
    develop:
      watch:
        - action: sync
          path: ./notifier/src
          target: /app/src
        - action: rebuild
          path: ./notifier/package-lock.json
```

### Debugging Inside Containers

- **Visual Studio**: "Container Tools" (Add → Docker Support). In Debug configuration it uses "fast mode": builds on the host and mounts the output into the `base` stage, then attaches `vsdbg`. That is why the generated Dockerfile has a `base` stage.
- **VS Code / .NET**: C# Dev Kit + Docker extension provide "Docker: Attach to .NET". Alternatively a Dev Container ([below](#dev-containers)).
- **Node**: expose the inspector and attach from VS Code.

```yaml
services:
  notifier:
    command: ["node", "--inspect=0.0.0.0:9229", "dist/index.js"]
    ports:
      - "127.0.0.1:9229:9229"
```

```jsonc
// .vscode/launch.json
{
  "type": "node",
  "request": "attach",
  "name": "Attach to notifier",
  "address": "localhost",
  "port": 9229,
  "localRoot": "${workspaceFolder}/notifier",
  "remoteRoot": "/app"
}
```

### Dev Containers

A dev container makes the **entire development environment** a container: SDKs, CLI tools, VS Code extensions. A new team member opens the repo, VS Code (or GitHub Codespaces) builds the container, and everything works.

```jsonc
// .devcontainer/devcontainer.json
{
  "name": "order-service",
  "dockerComposeFile": ["../compose.yaml", "docker-compose.devcontainer.yml"],
  "service": "devcontainer",
  "workspaceFolder": "/workspaces/order-service",
  "runServices": ["sqlserver", "redis", "azurite"],
  "features": {
    "ghcr.io/devcontainers/features/dotnet:2": { "version": "10.0" },
    "ghcr.io/devcontainers/features/node:1": { "version": "24" },
    "ghcr.io/devcontainers/features/azure-cli:1": {},
    "ghcr.io/devcontainers/features/kubectl-helm-minikube:1": {}
  },
  "customizations": {
    "vscode": {
      "extensions": ["ms-dotnettools.csdevkit", "ms-azuretools.vscode-docker", "dbaeumer.vscode-eslint"]
    }
  },
  "forwardPorts": [5000, 8081],
  "postCreateCommand": "dotnet restore && npm --prefix notifier ci"
}
```

```yaml
# .devcontainer/docker-compose.devcontainer.yml
services:
  devcontainer:
    image: mcr.microsoft.com/devcontainers/base:ubuntu
    volumes:
      - ..:/workspaces/order-service:cached
    command: sleep infinity
```

### Scaffolding

`docker init` generates a reasonable `Dockerfile`, `.dockerignore` and `compose.yaml` for .NET, Node and other stacks. Good starting point, but review it against this handbook.

---

## 14. Building .NET Images Without a Dockerfile

Since .NET 8 the SDK can build OCI images directly, with no Dockerfile and even without Docker installed (it can push straight to a registry).

```bash
dotnet publish src/OrderService.Api \
  --os linux --arch x64 \
  -c Release \
  /t:PublishContainer \
  -p ContainerRepository=order-api \
  -p ContainerImageTags='"1.4.2;git-3f2c1ab"'
```

Configure in the `.csproj` instead of the command line:

```xml
<PropertyGroup>
  <ContainerRepository>order-api</ContainerRepository>
  <ContainerFamily>noble-chiseled</ContainerFamily>
  <ContainerImageTags>$(Version);latest-dev</ContainerImageTags>
  <ContainerUser>app</ContainerUser>
</PropertyGroup>

<ItemGroup>
  <ContainerPort Include="8080" Type="tcp" />
  <ContainerEnvironmentVariable Include="DOTNET_gcServer" Value="1" />
  <ContainerLabel Include="org.opencontainers.image.source" Value="https://github.com/contoso/order-service" />
</ItemGroup>
```

```bash
# Push directly to ACR (uses your docker / az acr login credentials)
az acr login -n contoso
dotnet publish src/OrderService.Api --os linux --arch x64 -c Release \
  /t:PublishContainer -p ContainerRegistry=contoso.azurecr.io
```

| Dockerfile                                        | SDK container publish                                  |
| ------------------------------------------------- | ------------------------------------------------------ |
| Full control (apt packages, multiple binaries)    | Only what MSBuild properties allow                     |
| Works for any language                            | .NET only                                              |
| Needs Docker/BuildKit                             | Needs only the .NET SDK                                |
| You manage base image choice and layering         | Sensible defaults (non-root, chiseled option, port 8080) |

Use SDK publish for straightforward APIs and workers, and a Dockerfile when you need OS packages, multiple processes, custom build steps, or one consistent approach across .NET and Node services.

---

# Part III: Production Engineering (Advanced)

## 15. Under the Hood: Namespaces, cgroups, OverlayFS

### Why This Matters

Every hard production question ("why was my pod OOMKilled at 60% heap?", "why does the container see 64 CPUs?", "why can root in a container escape?") is answered by three kernel features.

### 1. Namespaces: What a Process Can See

| Namespace | Isolates                                  | Effect inside the container                         |
| --------- | ----------------------------------------- | --------------------------------------------------- |
| `pid`     | Process IDs                               | Your app is PID 1; host processes invisible         |
| `net`     | Interfaces, IPs, ports, routing, iptables | Own `localhost`, own port 8080                      |
| `mnt`     | Mount points                              | Own root filesystem                                 |
| `uts`     | Hostname                                  | `HOSTNAME` = container ID (or pod name in k8s)      |
| `ipc`     | Shared memory, semaphores                 |                                                     |
| `user`    | UID/GID mapping                           | Root inside can be unprivileged outside (if enabled)|
| `cgroup`  | View of the cgroup tree                   |                                                     |

Try it without Docker:

```bash
# A new PID namespace with its own /proc: ps shows only bash and ps
sudo unshare --pid --fork --mount-proc bash
ps aux
exit
```

Enter a running container's namespaces from the host (useful for distroless debugging):

```bash
PID=$(docker inspect -f '{{.State.Pid}}' order-api)
sudo nsenter -t "$PID" -n ss -tlnp     # use host's ss binary inside the container's network ns
sudo nsenter -t "$PID" -n ip addr
```

A Kubernetes **Pod** is simply several containers sharing the `net` (and optionally `ipc`/`pid`) namespace. That is why sidecars can reach the app on `localhost`. You can reproduce it with Docker:

```bash
docker run -d --name app order-api:dev
docker run --rm -it --network container:app nicolaka/netshoot curl -s localhost:8080/health/live
```

### 2. cgroups: How Much a Process Can Use

Control groups (v2 on all modern distros and AKS node images) limit and account for CPU, memory, PIDs and I/O.

```bash
docker run -d --name limited --memory=256m --cpus=0.5 --pids-limit=100 order-api:dev

# Look at the limits from inside the container (cgroup v2)
docker exec limited cat /sys/fs/cgroup/memory.max     # 268435456
docker exec limited cat /sys/fs/cgroup/cpu.max        # 50000 100000  (quota/period in µs)
```

- **Memory limit** is a hard ceiling. Exceeding it makes the kernel's OOM killer kill the process (exit code **137**, `OOMKilled: true`).
- **CPU limit** is a quota per 100 ms period. `--cpus=0.5` = 50 ms of CPU time per 100 ms. Exceeding it means **throttling** (the process is paused until the next period), not killing. This causes latency spikes that look like "the app is slow" rather than an error.

### 3. OverlayFS: How Layers Become a Filesystem

```
  merged view (what the container sees as "/")
  ─────────────────────────────────────────────
  upperdir   (container writable layer)   ← writes go here (copy-on-write)
  lowerdir 3 (COPY /app/publish)
  lowerdir 2 (aspnet runtime)
  lowerdir 1 (ubuntu base)
```

```bash
docker inspect -f '{{json .GraphDriver.Data}}' order-api | jq
```

Modifying a file from a lower layer copies the **whole file** into the upper layer first. Databases or heavy log writes inside the container filesystem are therefore slow; use volumes.

### 4. Capabilities and seccomp

Root privileges in Linux are split into ~40 **capabilities** (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, `CAP_CHOWN`...). Docker grants a reduced default set, and a **seccomp** profile blocks ~40+ dangerous syscalls. `--privileged` removes all of this. See [section 20](#20-container-security-hardening).

---

## 16. Process Lifecycle: PID 1, Signals, Graceful Shutdown

### The Problem

During every deployment, the orchestrator stops old containers. If the app doesn't shut down gracefully, in-flight HTTP requests fail with 502s, a Service Bus message is processed twice, or a half-written batch is lost. Most of these come from one of three mistakes: shell-form `CMD`, a PID 1 that ignores `SIGTERM`, or a shutdown timeout shorter than the drain time.

### The Stop Sequence

```
docker stop / kubectl delete pod / rolling update
      │
      ▼
 SIGTERM to PID 1 ───── app drains: stop accepting work, finish in-flight, flush, close
      │
      │  grace period (docker: 10s default, Kubernetes: 30s default)
      ▼
 SIGKILL (cannot be caught) ── process dies immediately, exit code 137
```

### PID 1 Is Special

The kernel treats PID 1 differently: **signals with a default action are ignored unless the process installs a handler**. A normal process dies on SIGTERM by default; PID 1 does not.

- **.NET**: the Generic Host registers a SIGTERM handler. Works out of the box.
- **Node.js**: has **no** default SIGTERM handler. As PID 1, `node server.js` ignores `docker stop` and gets killed after the timeout. You must handle it or use an init.
- **Shell-form CMD**: `/bin/sh` is PID 1 and does not forward signals to the child.

PID 1 also has to **reap zombie processes** (orphaned children). Apps that spawn child processes (Puppeteer, `child_process`, shelling out to `ffmpeg`) need a proper init.

```bash
# Docker: inject tini as PID 1
docker run --init order-api
```

```yaml
# Compose
services:
  notifier:
    init: true
```

```dockerfile
# Or bake tini into the image
RUN apt-get update && apt-get install -y --no-install-recommends tini && rm -rf /var/lib/apt/lists/*
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "dist/index.js"]
```

### Entrypoint Scripts Must `exec`

```sh
#!/bin/sh
# docker-entrypoint.sh
set -e
# ...prepare config, wait for something, etc...
exec "$@"     # replace the shell with the app, so the app becomes PID 1
```

```dockerfile
COPY --chmod=0755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["node", "dist/index.js"]
```

Without `exec`, the shell stays PID 1 and the app never sees SIGTERM.

### Graceful Shutdown in .NET

```csharp
var builder = WebApplication.CreateBuilder(args);

// Default is 30s since .NET 8. Keep it BELOW the orchestrator's grace period.
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));

builder.Services.AddHostedService<OrderEventsConsumer>();
var app = builder.Build();

app.Lifetime.ApplicationStopping.Register(() =>
    app.Logger.LogInformation("SIGTERM received, draining..."));

app.Run();
```

```csharp
public sealed class OrderEventsConsumer(ILogger<OrderEventsConsumer> logger, IQueueClient queue)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // stoppingToken is cancelled when SIGTERM arrives
        while (!stoppingToken.IsCancellationRequested)
        {
            var msg = await queue.ReceiveAsync(stoppingToken);
            if (msg is null) continue;

            // Don't pass stoppingToken here: let the current message finish
            // within ShutdownTimeout instead of aborting halfway.
            await ProcessAsync(msg, CancellationToken.None);
            await queue.CompleteAsync(msg);
        }
        logger.LogInformation("Consumer stopped cleanly");
    }

    private Task ProcessAsync(QueueMessage msg, CancellationToken ct) => Task.CompletedTask;
}
```

Kestrel stops accepting new connections on SIGTERM and waits for in-flight requests up to `ShutdownTimeout`.

### Graceful Shutdown in Node.js

```ts
// src/index.ts
import http from "node:http";
import { createApp } from "./app";
import { redis } from "./redis";

const server = http.createServer(createApp());
server.listen(3000);

let shuttingDown = false;

async function shutdown(signal: string) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(JSON.stringify({ level: "info", msg: `${signal} received, draining` }));

  // Hard deadline, below the orchestrator's grace period
  setTimeout(() => process.exit(1), 25_000).unref();

  server.close();                  // stop accepting new connections
  server.closeIdleConnections();   // drop keep-alive sockets with no request in flight
  await redis.quit();              // flush and close dependencies
  process.exit(0);
}

process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));
```

### Timeouts Must Nest

```
 app drain timeout (25s)  <  container grace period (30s)  <  load balancer deregistration + rollout budget
```

```bash
docker stop -t 30 order-api
```

```yaml
services:
  order-api:
    stop_grace_period: 30s
```

In Kubernetes this becomes `terminationGracePeriodSeconds`, plus a `preStop` hook that delays shutdown a few seconds so the load balancer stops sending traffic first. That detail belongs in the Kubernetes topic, but the app-side contract (handle SIGTERM, drain, exit within the deadline) is set here.

### Exit Codes Decoder

| Code | Meaning                                          | Typical cause                                         |
| ---- | ------------------------------------------------ | ----------------------------------------------------- |
| 0    | Success                                          | Job finished                                          |
| 1    | Application error                                | Unhandled exception, failed startup                   |
| 125  | Docker itself failed                             | Bad `docker run` flag                                 |
| 126  | Command not executable                           | Missing `chmod +x`, wrong arch binary                 |
| 127  | Command not found                                | Typo in ENTRYPOINT, missing binary in distroless      |
| 134  | SIGABRT (128+6)                                  | .NET fatal error / native crash, `Environment.FailFast` |
| 137  | SIGKILL (128+9)                                  | **OOMKilled** or killed after grace period            |
| 139  | SIGSEGV (128+11)                                 | Native crash, musl/glibc mismatch                     |
| 143  | SIGTERM (128+15)                                 | Stopped by SIGTERM without handling it gracefully     |

```bash
docker inspect -f 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}} err={{.State.Error}}' order-api
```

---

## 17. Resource Limits and Runtime Memory Behavior

### The Problem

On App Service you choose a plan size and the app has the whole VM. In containers you set limits per container, and both the .NET runtime and Node.js size their heaps, thread pools and GC from what they *think* the machine looks like. If that view is wrong or the limits are tight, you get OOMKills, GC thrashing or thread pool starvation.

### Setting Limits

```bash
# --memory-swap equal to --memory means no swap
docker run \
  --memory=512m --memory-swap=512m \
  --cpus=1.5 \
  --pids-limit=256 \
  order-api:dev

docker stats --no-stream
```

### .NET in Containers

The .NET runtime is cgroup-aware:

- **`Environment.ProcessorCount`** reflects the CPU limit (rounded up). `--cpus=1.5` → 2. This drives Server GC heap count and thread pool sizing.
- **GC heap hard limit** defaults to **75% of the container memory limit** when a limit is set. The other 25% is for native memory, thread stacks, the JIT, and unmanaged buffers.
- **Server GC** (default for ASP.NET Core) creates one heap per core. With DATAS (Dynamic Adaptation To Application Sizes, on by default since .NET 9) it adapts heap count to load, which reduces memory in small containers.

Tuning knobs (environment variables; GC values are read as **hexadecimal**):

```bash
# Allow the GC heap to use 85% of the limit (0x55 = 85)
DOTNET_GCHeapHardLimitPercent=0x55

# Use Workstation GC for tiny containers / background workers (lower memory)
DOTNET_gcServer=0

# Pretend there are N CPUs (when limit math gives a bad value)
DOTNET_PROCESSOR_COUNT=2
```

Or in the `.csproj` (preferred, because it's version-controlled and not hex):

```xml
<PropertyGroup>
  <ServerGarbageCollector>true</ServerGarbageCollector>
  <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>
</PropertyGroup>
```

**Symptom: OOMKilled but GC heap was only 60% full.** The limit counts *all* memory in the cgroup: managed heap, native allocations (e.g. `SqlClient`, `System.Drawing`, gRPC buffers), thread stacks and sometimes page cache. Investigate with `dotnet-counters` and `dotnet-gcdump`:

```bash
# Tools image approach: add diagnostic tools in a debug variant of the image, or
# use a sidecar sharing the PID namespace and /tmp (diagnostic IPC socket lives there)
docker run --rm -it --pid=container:order-api -v order-api-tmp:/tmp \
  mcr.microsoft.com/dotnet/sdk:10.0 \
  sh -c "dotnet tool install -g dotnet-counters && ~/.dotnet/tools/dotnet-counters monitor -p 1"
```

(For this to work the API container must mount the same volume at `/tmp`. `dotnet-monitor` is a purpose-built sidecar image for this: `mcr.microsoft.com/dotnet/monitor`.)

**Symptom: thread pool starvation with `--cpus=0.5`.** `ProcessorCount` becomes 1, the thread pool starts with 1 minimum worker thread, and sync-over-async code (`.Result`, `.Wait()`) deadlocks or crawls. Fix the code first; as a mitigation raise `ThreadPool.SetMinThreads` or avoid CPU limits below 1 for ASP.NET Core apps.

### Node.js in Containers

- V8's default old-space heap limit is derived from available memory. Recent Node versions read cgroup limits, but the behaviour has changed across versions, so **set it explicitly** to about 75% of the container limit.
- `UV_THREADPOOL_SIZE` (default 4) limits concurrent filesystem, DNS (`dns.lookup`), crypto and zlib work.

```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=384"
```

```bash
# for a 512 MiB container
docker run --memory=512m -e NODE_OPTIONS="--max-old-space-size=384" notifier
```

When the heap limit is hit, Node crashes with `FATAL ERROR: Reached heap limit` (exit 134) rather than being OOMKilled: easier to diagnose.

Node is single-threaded for JS. One container per CPU core is usually better than the `cluster` module inside a container; let the orchestrator scale replicas.

### Choosing Values

| Resource | Guidance                                                                                    |
| -------- | ------------------------------------------------------------------------------------------- |
| Memory   | Always set a limit. Measure steady-state + peak under load, add 25–50% headroom.            |
| CPU      | Set a **request** (scheduling guarantee). Many teams avoid hard CPU **limits** in Kubernetes to prevent throttling; others require them for fairness. Know both sides of the debate. |
| PIDs     | Set a limit to contain fork bombs and runaway thread creation.                               |

---

## 18. Health Checks

### Three Questions

| Question                                         | Kubernetes probe | If it fails                    |
| ------------------------------------------------ | ---------------- | ------------------------------ |
| Has the app finished starting?                   | startup          | Keep waiting (up to a limit)   |
| Is the process alive and not deadlocked?         | liveness         | **Restart** the container      |
| Can it serve traffic right now?                  | readiness        | **Remove from load balancer**  |

The most common production mistake: **a liveness check that calls the database.** When the database has a blip, every replica fails liveness and gets restarted at the same time, turning a brief dependency outage into a full outage. Liveness checks only the process itself; readiness may check critical dependencies.

### ASP.NET Core Implementation

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddSqlServer(
        builder.Configuration.GetConnectionString("OrdersDb")!,
        name: "sql", tags: ["ready"])                 // AspNetCore.HealthChecks.SqlServer
    .AddRedis(
        builder.Configuration.GetConnectionString("Redis")!,
        name: "redis", tags: ["ready"]);              // AspNetCore.HealthChecks.Redis

var app = builder.Build();

app.MapHealthChecks("/health/live",  new() { Predicate = r => r.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
```

### Node Implementation

```ts
let ready = false;

app.get("/health/live", (_req, res) => res.status(200).send("ok"));

app.get("/health/ready", async (_req, res) => {
  if (!ready || shuttingDown) return res.status(503).send("not ready");
  try {
    await redis.ping();
    res.status(200).send("ok");
  } catch {
    res.status(503).send("redis unavailable");
  }
});

await connectEverything();
ready = true;
```

Returning 503 from readiness as soon as SIGTERM arrives lets load balancers drain the instance before it closes.

### Docker HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=15s --timeout=3s --start-period=20s --retries=3 \
  CMD curl -fsS http://localhost:8080/health/live || exit 1
```

`docker ps` then shows `(healthy)` / `(unhealthy)`, and Compose can use it for `depends_on: condition: service_healthy`.

**Important:** Docker does not restart unhealthy containers on its own (only Swarm does), and **Kubernetes and Azure Container Apps ignore `HEALTHCHECK` entirely**. They use their own probes configured in the deployment manifest.

**Chiseled/distroless images have no `curl` or shell.** Options:

1. Skip `HEALTHCHECK` in the image; define health in Compose for local dev and in probes for Kubernetes. (Recommended.)
2. Ship a tiny health-check binary in the image:

```csharp
// Program.cs: support "dotnet OrderService.Api.dll --healthcheck"
if (args.Contains("--healthcheck"))
{
    using var http = new HttpClient { Timeout = TimeSpan.FromSeconds(2) };
    try
    {
        var r = await http.GetAsync("http://localhost:8080/health/live");
        return r.IsSuccessStatusCode ? 0 : 1;
    }
    catch { return 1; }
}
```

```dockerfile
HEALTHCHECK CMD ["dotnet", "OrderService.Api.dll", "--healthcheck"]
```

(The second approach starts a whole .NET process per check, so keep the interval generous.)

---

## 19. Logging and Observability

### The Rules

1. **Write logs to stdout/stderr.** Never to files inside the container. The platform (Docker log driver, Kubernetes node agent, Container Apps) collects the streams.
2. **Write structured JSON**, one event per line, so Log Analytics / Elasticsearch can query fields.
3. **Use OpenTelemetry** for traces and metrics, configured by environment variables, so the same image can export to Azure Monitor, Jaeger or the Aspire dashboard.

### .NET Structured Console Logging

```csharp
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o =>
{
    o.IncludeScopes = true;
    o.TimestampFormat = "yyyy-MM-ddTHH:mm:ss.fffZ";
    o.UseUtcTimestamp = true;
});
```

Or with Serilog:

```csharp
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console(new Serilog.Formatting.Compact.RenderedCompactJsonFormatter()));
```

### OpenTelemetry Wiring (.NET)

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(
        serviceName: builder.Configuration["OTEL_SERVICE_NAME"] ?? "order-api",
        serviceVersion: Environment.GetEnvironmentVariable("APP_VERSION")))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation())
    .UseOtlpExporter();   // reads OTEL_EXPORTER_OTLP_ENDPOINT

// For Azure Monitor / Application Insights instead:
// builder.Services.AddOpenTelemetry().UseAzureMonitor();  // Azure.Monitor.OpenTelemetry.AspNetCore
```

```bash
docker run \
  -e OTEL_SERVICE_NAME=order-api \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 \
  -e OTEL_RESOURCE_ATTRIBUTES=deployment.environment=staging \
  order-api:1.4.2
```

### Node Structured Logging

```ts
import pino from "pino";
export const log = pino({
  level: process.env.LOG_LEVEL ?? "info",
  base: { service: "notifier", version: process.env.APP_VERSION },
});
log.info({ orderId }, "notification sent");
```

### Docker Log Drivers and Rotation

The default `json-file` driver **does not rotate**. A chatty container eventually fills the disk on a long-running host. Configure the daemon:

```json
// /etc/docker/daemon.json
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" }
}
```

Or per container: `docker run --log-opt max-size=20m --log-opt max-file=5 ...`

Kubernetes nodes rotate container logs via the kubelet, and AKS ships them to Log Analytics with Container Insights. So on AKS you rarely touch log drivers, but stdout + JSON still applies.

---

## 20. Container Security Hardening

### Threat Model

```
 ┌────────────── what can go wrong ───────────────────────────────────────┐
 │ 1. Vulnerable packages in the image (OpenSSL CVE, old npm dependency)  │
 │ 2. App compromise → attacker has a shell, tools, root inside container │
 │ 3. Container escape → kernel exploit / misconfig gives host access    │
 │ 4. Secrets leaked via image layers, env vars, logs                     │
 │ 5. Supply chain: tampered base image or image swapped in the registry │
 └────────────────────────────────────────────────────────────────────────┘
```

Defence in depth: minimise what is in the image, minimise what the process can do, and verify where the image came from.

### Image-Level Practices

```dockerfile
# 1. Minimal, pinned base
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled@sha256:<digest>

# 2. Non-root numeric user (Kubernetes runAsNonRoot can only verify numeric UIDs)
USER 1654

# 3. Unprivileged port (>1024) so no NET_BIND_SERVICE capability is needed
EXPOSE 8080

# 4. App files owned by root, not writable by the app user
COPY --from=publish /app/publish /app
```

For images that don't ship a non-root user:

```dockerfile
RUN groupadd --system --gid 10001 app && \
    useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
USER 10001
```

### Runtime Practices

```bash
# --read-only            immutable root filesystem
# --tmpfs /tmp           writable scratch only where needed
# --cap-drop=ALL         no Linux capabilities
# no-new-privileges      block setuid escalation
docker run -d --name order-api \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  --user 1654:1654 \
  --pids-limit=256 --memory=512m --cpus=1 \
  -p 127.0.0.1:5000:8080 \
  order-api:1.4.2
```

Every flag maps to a Kubernetes `securityContext` field, so getting the app working under these flags now saves pain later:

```yaml
# preview of the Kubernetes equivalent
securityContext:
  runAsNonRoot: true
  runAsUser: 1654
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

**ASP.NET Core and read-only rootfs**: Data Protection may try to write keys to the home directory, and some libraries write temp files. Point those at `/tmp` or, better, external storage ([section 25](#25-stateful-pitfalls-for-net-apps-in-containers)).

### Things to Never Do in Production

| Anti-pattern                                     | Why                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------- |
| `--privileged`                                   | Disables nearly all isolation; trivial host takeover                |
| `-v /var/run/docker.sock:/var/run/docker.sock`   | Full control of the Docker daemon = root on the host                |
| Running as root                                  | A container escape lands as root on the host (without userns)      |
| `--network host` without need                    | No network isolation                                                |
| Secrets in `ENV`/`ARG`/image layers              | Readable by anyone who can pull the image                           |
| `:latest` or unpinned bases                      | Non-reproducible; silent changes                                    |
| SSH server inside the container                  | Use `docker exec` / `kubectl exec` / ephemeral debug containers     |

### Rootless Docker and User Namespaces

- **Rootless mode**: the Docker daemon itself runs as an unprivileged user. Container root maps to your user on the host.
- **`userns-remap`**: the daemon remaps container UID 0 to a high unprivileged UID range on the host.
- **Podman** is rootless by default.

AKS also supports user namespaces for pods (`hostUsers: false`) on recent versions; another Kubernetes-topic item that builds on this concept.

---

## 21. Supply Chain: Scanning, SBOM, Signing

### The Problem

Your image is ~95% code you didn't write: OS packages, the .NET runtime, NuGet and npm packages. A new CVE in any of them makes your image vulnerable **without any code change on your side**. You also need to prove to production that the image running is the one CI built.

### 1. Vulnerability Scanning

```bash
# Trivy (open source, widely used in CI)
trivy image --severity HIGH,CRITICAL --exit-code 1 --ignore-unfixed contoso.azurecr.io/order-api:1.4.2

# Docker Scout
docker scout cves contoso.azurecr.io/order-api:1.4.2
docker scout recommendations contoso.azurecr.io/order-api:1.4.2   # suggests better base images

# Scan dependencies and IaC in the repo too
trivy fs --scanners vuln,secret,misconfig .
```

In Azure, **Microsoft Defender for Containers** scans images in ACR continuously and reports findings in Defender for Cloud, including images already deployed to AKS.

Scanning strategy:

| When                    | What                                                  |
| ----------------------- | ----------------------------------------------------- |
| Pull request            | Scan the built image; fail on fixable CRITICAL/HIGH   |
| Registry (continuous)   | Defender/Trivy re-scan existing images for new CVEs   |
| Scheduled (nightly)     | Rebuild with `--pull` so base image patches land      |
| Admission (Kubernetes)  | Block unsigned or non-compliant images                |

### 2. SBOM (Software Bill of Materials)

A machine-readable list of every package in the image. When the next "Log4Shell" lands, you query SBOMs instead of guessing.

```bash
# Attach SBOM and provenance attestations at build time
docker buildx build \
  --sbom=true \
  --provenance=mode=max \
  -t contoso.azurecr.io/order-api:1.4.2 --push .

# Or generate separately
syft contoso.azurecr.io/order-api:1.4.2 -o spdx-json > sbom.spdx.json
docker scout sbom contoso.azurecr.io/order-api:1.4.2
```

### 3. Provenance (SLSA)

`--provenance=mode=max` records how the image was built: source repo, commit, builder, build arguments. This is the basis of SLSA build levels.

### 4. Signing

Signing proves the image came from your pipeline and was not altered.

```bash
# Sigstore cosign, keyless (uses the CI's OIDC identity, e.g. GitHub Actions)
cosign sign contoso.azurecr.io/order-api@sha256:<digest>
cosign verify contoso.azurecr.io/order-api@sha256:<digest> \
  --certificate-identity-regexp 'https://github.com/contoso/order-service/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

```bash
# Notation (Notary Project): Microsoft's recommended path for ACR, with keys in Azure Key Vault
notation sign --key order-signing-key contoso.azurecr.io/order-api@sha256:<digest>
notation verify contoso.azurecr.io/order-api@sha256:<digest>
```

Always sign and deploy **by digest**, never by tag; a tag can be moved after signing.

Enforcement happens at deploy time: on AKS via Azure Policy with Ratify, or Kyverno/Connaisseur image verification policies. That is covered in the Kubernetes topic.

### 5. Keep Dependencies Moving

- **Renovate or Dependabot** for base image digests, NuGet and npm packages.
- **ACR Tasks base image triggers** rebuild your image automatically when the base image is updated ([section 23](#23-registries-and-azure-container-registry)).

---

## 22. Multi-Architecture Images

### The Problem

Developers on Apple Silicon build `linux/arm64` images; production AKS nodes are `linux/amd64`. Pushing an arm64-only image results in `exec format error` at runtime. Meanwhile Arm-based Azure VMs (Ampere/Cobalt) are often cheaper per core, so you may *want* arm64 in production.

### Building for Multiple Platforms

```bash
docker buildx create --name multi --use --bootstrap
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t contoso.azurecr.io/order-api:1.4.2 \
  --push .

docker buildx imagetools inspect contoso.azurecr.io/order-api:1.4.2
```

The result is one tag pointing to an image index with two manifests.

### Emulation vs Cross-Compilation

By default, building the non-native platform runs every `RUN` step under **QEMU emulation**, which can be 5 to 20 times slower. The better approach for .NET and Node is to run the **build stage on the native platform** and only produce output for the target platform:

```dockerfile
# syntax=docker/dockerfile:1
# Build stage always runs on the builder's native arch (fast)
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
WORKDIR /src

COPY src/OrderService.Api/*.csproj src/OrderService.Api/
RUN dotnet restore src/OrderService.Api -a $TARGETARCH

COPY . .
RUN dotnet publish src/OrderService.Api -a $TARGETARCH --no-restore -c Release -o /app

# Runtime stage uses the target platform's base image
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "OrderService.Api.dll"]
```

The .NET SDK maps `TARGETARCH` values (`amd64`, `arm64`) to the right runtime identifiers. Pure IL is architecture-neutral anyway; what changes is the apphost and native assets.

For Node, pure-JS dependencies are architecture-neutral, but **native modules must be installed for the target architecture**. Either run `npm ci` in a stage built for the target platform (emulated), or rely on packages that download per-platform prebuilds.

### Quick Fixes

```bash
# Force amd64 locally on an ARM Mac (runs emulated)
docker build --platform linux/amd64 -t order-api:dev .
docker run --platform linux/amd64 order-api:dev
```

---

## 23. Registries and Azure Container Registry

### Registry Options

| Registry                     | Notes                                                              |
| ---------------------------- | ------------------------------------------------------------------ |
| Docker Hub                   | Default public registry; **pull rate limits** for anonymous/free users |
| Microsoft Artifact Registry (`mcr.microsoft.com`) | Official .NET, SQL Server, Azure images            |
| Azure Container Registry     | Private, Entra ID integrated, geo-replication, Tasks, Defender     |
| GitHub Container Registry    | `ghcr.io`, ties into GitHub Actions permissions                    |

### ACR Essentials

```bash
# Create (Basic < Standard < Premium; Premium = geo-replication, private endpoints, more throughput)
az acr create -g rg-shop -n contoso --sku Premium

# Log in Docker using your Entra ID identity (token valid ~3 hours)
az acr login -n contoso

docker tag order-api:dev contoso.azurecr.io/order-api:1.4.2
docker push contoso.azurecr.io/order-api:1.4.2

# Browse
az acr repository list -n contoso -o table
az acr repository show-tags -n contoso --repository order-api --orderby time_desc -o table
az acr manifest list-metadata -r contoso -n order-api
```

### Authentication Options (Best to Worst)

| Method                                           | Use for                                         |
| ------------------------------------------------ | ----------------------------------------------- |
| **Managed identity** with `AcrPull` role         | AKS kubelet identity, Container Apps, App Service |
| **Workload identity federation (OIDC)**          | GitHub Actions / Azure DevOps push without secrets |
| Service principal with `AcrPush`/`AcrPull`       | Legacy CI systems                               |
| Repository-scoped tokens                         | Third parties needing access to one repo        |
| Admin user                                       | **Disable it.** Single shared credential        |

```bash
# AKS: grant the cluster's kubelet identity pull rights
az aks update -g rg-shop -n aks-shop --attach-acr contoso

# Container Apps: use a managed identity for pulls
az containerapp registry set -g rg-shop -n order-api \
  --server contoso.azurecr.io --identity system
```

### Building in the Cloud: ACR Tasks

No local Docker needed; the build runs in Azure and pushes into the registry.

```bash
# One-off cloud build of the current directory
az acr build -r contoso -t order-api:{{.Run.ID}} -f src/OrderService.Api/Dockerfile .

# Automatic rebuild on git commit AND when the base image is patched
az acr task create -r contoso -n order-api-build \
  --context https://github.com/contoso/order-service.git#main \
  --file src/OrderService.Api/Dockerfile \
  --image order-api:{{.Run.ID}} \
  --git-access-token $GITHUB_PAT \
  --base-image-trigger-enabled true
```

### Avoiding Docker Hub Limits and Upstream Risk

```bash
# Import a public image into your own registry (no local pull/push)
az acr import -n contoso --source docker.io/library/redis:7-alpine --image mirror/redis:7-alpine

# Or create a pull-through cache rule (artifact cache)
az acr cache create -r contoso -n redis-cache \
  --source-repo docker.io/library/redis --target-repo cache/redis
```

Production clusters should pull only from **your** registry. That makes them independent of Docker Hub outages and rate limits, and lets you enforce scanning.

### Immutability and Retention

```bash
# Lock a released tag so it can't be overwritten or deleted
az acr repository update -n contoso --image order-api:1.4.2 --write-enabled false --delete-enabled false

# Scheduled cleanup: delete dev tags older than 30 days, keep the 10 newest
az acr task create -r contoso -n purge-dev --schedule "0 3 * * *" --context /dev/null \
  --cmd "acr purge --filter 'order-api:^git-.*' --ago 30d --keep 10 --untagged"
```

### Network Isolation

Premium SKU supports **private endpoints** and disabling public network access. AKS and Container Apps in the same VNet then pull privately; CI agents need VNet access (self-hosted agents) or must use `az acr build`.

---

## 24. CI/CD Pipelines for Images

### Pipeline Shape

```
 PR:    lint Dockerfile → build (target=test) → build final → scan → (no push)
 main:  build test → build final (multi-arch, cache) → scan → push by commit tag
        → SBOM + provenance → sign digest → update deployment (GitOps / helm / az)
 tag:   retag the already-tested digest as 1.4.2 (no rebuild) → promote to prod
```

Key principle: **build once, promote the same digest.** Rebuilding for production means you deploy something that was never tested.

### GitHub Actions to ACR (OIDC, No Stored Secrets)

```yaml
# .github/workflows/order-api.yml
name: order-api

on:
  push:
    branches: [main]
    paths: ["src/**", "tests/**", ".github/workflows/order-api.yml"]
  pull_request:

permissions:
  contents: read
  id-token: write         # OIDC to Azure and for keyless signing
  packages: write

env:
  REGISTRY: contoso.azurecr.io
  IMAGE: order-api

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - name: Lint Dockerfile
        uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: src/OrderService.Api/Dockerfile

      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3

      - name: Unit tests inside the build
        uses: docker/build-push-action@v6
        with:
          context: .
          file: src/OrderService.Api/Dockerfile
          target: test
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Azure login (federated credential, no secret)
        if: github.event_name == 'push'
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: ACR login
        if: github.event_name == 'push'
        run: az acr login -n ${REGISTRY%%.*}

      - name: Image metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE }}
          tags: |
            type=sha,prefix=git-
            type=ref,event=branch

      - name: Build and push
        id: push
        uses: docker/build-push-action@v6
        with:
          context: .
          file: src/OrderService.Api/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name == 'push' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: BUILD_VERSION=${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          sbom: true
          provenance: mode=max

      - name: Scan
        if: github.event_name == 'push'
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE }}@${{ steps.push.outputs.digest }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"

      - name: Sign
        if: github.event_name == 'push'
        uses: sigstore/cosign-installer@v3
      - if: github.event_name == 'push'
        run: cosign sign --yes ${{ env.REGISTRY }}/${{ env.IMAGE }}@${{ steps.push.outputs.digest }}
```

(Pin action versions to what's current in your org; use full commit SHAs for third-party actions if your security policy requires it.)

Notes on the workflow:

- The scan runs **after** push here so it can scan the multi-arch image by digest. Gate deployment on the scan result, or build with `load: true` for a single platform and scan before pushing.
- The **digest** output is what the deployment step should use.

### Azure DevOps Equivalent

```yaml
# azure-pipelines.yml
trigger:
  branches: { include: [main] }

pool:
  vmImage: ubuntu-latest

variables:
  registryConnection: acr-contoso      # service connection (workload identity federation)
  repository: order-api
  tag: git-$(Build.SourceVersion)

steps:
  - task: Docker@2
    displayName: Build and push
    inputs:
      command: buildAndPush
      containerRegistry: $(registryConnection)
      repository: $(repository)
      Dockerfile: src/OrderService.Api/Dockerfile
      buildContext: .
      tags: |
        $(tag)
        $(Build.BuildNumber)
```

For BuildKit features (cache mounts, secrets, multi-arch) in Azure DevOps, run `docker buildx build` in a script step instead of the `Docker@2` task.

### Promotion Without Rebuild

```bash
# Add a release tag to an existing, tested digest (no pull, no rebuild)
docker buildx imagetools create \
  --tag contoso.azurecr.io/order-api:1.4.2 \
  contoso.azurecr.io/order-api@sha256:<tested-digest>

# Or copy across registries (dev ACR -> prod ACR)
az acr import -n contosoprod --source contosodev.azurecr.io/order-api@sha256:<digest> --image order-api:1.4.2
```

---

## 25. Stateful Pitfalls for .NET Apps in Containers

Things that "just worked" on a single App Service instance or IIS box break when the app runs as many short-lived, replaceable containers.

### 1. ASP.NET Core Data Protection Keys

Data Protection encrypts auth cookies, antiforgery tokens and TempData. By default the key ring is stored on the local filesystem. In a container that means:

- After every restart/redeploy, keys are new → **all users are logged out**, antiforgery validation fails.
- With 3 replicas, each has different keys → **random 400s and logouts** depending on which replica serves the request.

```csharp
builder.Services.AddDataProtection()
    .SetApplicationName("order-service")
    .PersistKeysToAzureBlobStorage(new Uri(blobUriWithContainerAndBlobName), new DefaultAzureCredential())
    .ProtectKeysWithAzureKeyVault(new Uri(keyVaultKeyId), new DefaultAzureCredential());
```

(Packages `Azure.Extensions.AspNetCore.DataProtection.Blobs` and `.Keys`. Redis is another option via `PersistKeysToStackExchangeRedis`.)

### 2. Session State and In-Memory Cache

`AddDistributedMemoryCache()` / in-process session only works with sticky sessions. Use Redis (`AddStackExchangeRedisCache`) or `HybridCache` with a Redis L2. In-process `IMemoryCache` is fine for data that can be stale per replica.

### 3. Local File Writes

Uploads saved to `wwwroot/uploads` disappear with the container and aren't visible to other replicas. Use Blob Storage. With a read-only root filesystem this fails immediately, which is a good thing.

### 4. Scheduled and Background Jobs

A `BackgroundService` timer runs **on every replica**. Three replicas = the nightly report sent three times. Options: distributed lock (Redis/Blob lease), Hangfire/Quartz with clustered storage, or move the job to a Kubernetes `CronJob` / Container Apps job.

### 5. Reverse Proxy Headers

Behind an ingress, load balancer or Container Apps, TLS terminates before your container. The app sees plain HTTP from a private IP, so redirect URIs (OpenID Connect!), `Request.Scheme` and client IP logging are wrong.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownNetworks.Clear();     // .NET 10+: KnownIPNetworks. Trust the platform's proxy; restrict to known ranges if possible
    o.KnownProxies.Clear();
});

var app = builder.Build();
app.UseForwardedHeaders();      // first in the pipeline
```

Alternatively set `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`.

Also: **don't use `UseHttpsRedirection()` inside the container** when TLS terminates outside; it causes redirect loops or unnecessary redirects. Let the ingress enforce HTTPS.

### 6. SignalR and WebSockets

Multiple replicas need a backplane (Redis or Azure SignalR Service) and, for long polling fallbacks, sticky sessions.

### 7. Globalization and Time Zones

Chiseled images run in invariant globalization mode without tzdata (see [section 11](#11-choosing-base-images)). Symptoms: `CultureNotFoundException`, wrong currency formatting, `TimeZoneNotFoundException`. Choose `-extra` images or keep time in UTC and convert at the edge.

### 8. Startup Migrations

`context.Database.Migrate()` in `Program.cs` with several replicas starting together causes lock contention or duplicate migration attempts. Use a separate migration job ([section 12](#12-docker-compose-for-local-environments)).

---

## 26. Windows Containers

Relevant if you own legacy .NET Framework apps (ASP.NET MVC 5, WCF, Web Forms) that can't move to .NET 8+.

| Aspect               | Linux containers                         | Windows containers                                       |
| -------------------- | ---------------------------------------- | -------------------------------------------------------- |
| Runs                 | .NET (Core) 8+, Node, everything Linux   | .NET Framework 4.8, IIS, Windows-only dependencies       |
| Base images          | Tens to hundreds of MB                   | `servercore` ~2–5 GB, `nanoserver` ~100–300 MB (no .NET Framework) |
| Host compatibility   | Any Linux kernel                         | Process isolation requires **matching Windows build** (e.g. ltsc2022 on Server 2022) |
| Kubernetes           | Default                                  | Separate Windows node pools on AKS                       |

```dockerfile
# escape=`
FROM mcr.microsoft.com/dotnet/framework/sdk:4.8-windowsservercore-ltsc2022 AS build
WORKDIR /src
COPY . .
RUN msbuild LegacyShop.sln /p:Configuration=Release /p:DeployOnBuild=true /p:PublishProfile=FolderProfile

FROM mcr.microsoft.com/dotnet/framework/aspnet:4.8-windowsservercore-ltsc2022
WORKDIR /inetpub/wwwroot
COPY --from=build /src/LegacyShop/bin/app.publish/ .
```

Containerising .NET Framework apps on Windows is a valid **stepping stone** ("lift and shift to AKS Windows node pools") toward migration to modern .NET on Linux, which is cheaper and simpler to operate.

---

## 27. Troubleshooting Playbook

### First Five Commands

```bash
docker ps -a                                           # is it running? restarting? exited?
docker logs --tail 200 -t order-api                    # what did it say before dying?
docker inspect -f '{{json .State}}' order-api | jq     # exit code, OOMKilled, health
docker events --since 10m --filter container=order-api # start/die/oom/kill timeline
docker stats --no-stream                               # CPU/memory right now
```

### Symptom → Cause → Fix

| Symptom                                                | Likely cause                                          | Fix                                                            |
| ------------------------------------------------------ | ----------------------------------------------------- | -------------------------------------------------------------- |
| Container exits immediately, code 0                    | Main process finished (no foreground process)         | Run the server in the foreground; don't daemonise              |
| Exit 127 / `exec: "x": executable file not found`      | Wrong ENTRYPOINT, binary missing in distroless        | Check path; `docker run --entrypoint` with a shell variant     |
| `exec format error`                                    | arm64 image on amd64 host, or vice versa              | Build multi-arch or with `--platform`                          |
| `exec /entrypoint.sh: no such file or directory` (file exists) | Script has Windows CRLF line endings          | `.gitattributes`: `*.sh text eol=lf`                           |
| Exit 137, `OOMKilled: true`                            | Memory limit too low / leak / native memory           | Raise limit, profile, tune GC/heap ([section 17](#17-resource-limits-and-runtime-memory-behavior)) |
| Exit 137, `OOMKilled: false`                           | SIGKILL after grace period                            | Handle SIGTERM; check PID 1 ([section 16](#16-process-lifecycle-pid-1-signals-graceful-shutdown)) |
| `curl: (7) Failed to connect` from host                | App listens on 127.0.0.1 or wrong port                | Bind `0.0.0.0`; check `ASPNETCORE_HTTP_PORTS` and `-p` mapping |
| Containers can't resolve each other                    | Default bridge network                                | Use a user-defined network / Compose                           |
| `Permission denied` writing files                      | Non-root user + root-owned dir, or read-only rootfs   | Write to a volume/tmpfs; fix ownership with `COPY --chown`     |
| Every build reinstalls packages                        | Cache-busting `COPY . .` before restore               | Copy manifests first ([section 10](#10-build-cache-and-buildkit)) |
| `toomanyrequests` from Docker Hub                      | Pull rate limit                                       | Authenticate, mirror to ACR, use `mcr.microsoft.com`           |
| Works locally, `TimeZoneNotFoundException` in prod     | Chiseled image without tzdata                         | `-extra` variant                                               |
| Users logged out after every deploy                    | Data Protection keys in container                     | Persist keys externally ([section 25](#25-stateful-pitfalls-for-net-apps-in-containers)) |
| SSL errors to internal services                        | Corporate CA not in image trust store                 | Add CA cert at build (`update-ca-certificates`) or mount it    |

### Debugging Containers With No Shell

```bash
# 1. Docker Debug: attaches a toolbox shell with your container's filesystem and namespaces
docker debug order-api

# 2. Toolbox container sharing the target's network and PID namespaces
docker run --rm -it \
  --network container:order-api \
  --pid container:order-api \
  nicolaka/netshoot
#   now: curl localhost:8080/health/live, ss -tlnp, dig redis, tcpdump -i eth0 port 6379
#   and: ls -la /proc/1/root/app   (target's filesystem via /proc)

# 3. Copy files out of a container (works even on stopped containers)
docker cp order-api:/app/appsettings.json ./

# 4. Run the image with a different entrypoint (non-chiseled variants)
docker run --rm -it --entrypoint sh order-api:1.4.2

# 5. Inspect the filesystem of an image without running it
docker create --name tmp order-api:1.4.2 && docker export tmp | tar -t | less; docker rm tmp
```

Option 2 is exactly the model of Kubernetes **ephemeral debug containers** (`kubectl debug -it pod --image=nicolaka/netshoot --target=app`). Practise it with Docker first.

### Build Debugging

```bash
docker build --progress=plain --no-cache .     # full output of every step
docker build --target build -t dbg . && docker run --rm -it --entrypoint bash dbg  # inspect an intermediate stage
docker buildx du                               # build cache usage
```

---

# Part IV: Bridge to Kubernetes (Expert)

## 28. The Container Contract for Orchestrators

Kubernetes doesn't care what language your app is in. It assumes your container honours a contract. If the image honours it, moving from Compose to Container Apps to AKS is mostly YAML. If not, every platform exposes the gaps as outages.

| #  | Contract item                                   | Where it was covered                                                      |
| -- | ----------------------------------------------- | ------------------------------------------------------------------------- |
| 1  | Immutable image, identified by digest           | [4](#4-images-layers-tags-and-digests), [24](#24-cicd-pipelines-for-images) |
| 2  | All config from env vars / mounted files        | [8](#8-configuration-and-environment-variables)                           |
| 3  | Stateless; state in backing services            | [7](#7-storage-volumes-bind-mounts-and-tmpfs), [25](#25-stateful-pitfalls-for-net-apps-in-containers) |
| 4  | Logs to stdout/stderr, structured               | [19](#19-logging-and-observability)                                       |
| 5  | Handles SIGTERM, drains within a deadline       | [16](#16-process-lifecycle-pid-1-signals-graceful-shutdown)               |
| 6  | Separate liveness and readiness endpoints       | [18](#18-health-checks)                                                   |
| 7  | Starts fast; heavy work (migrations) elsewhere  | [12](#12-docker-compose-for-local-environments)                           |
| 8  | Runs as non-root, read-only rootfs, no caps     | [20](#20-container-security-hardening)                                    |
| 9  | Listens on an unprivileged port on 0.0.0.0      | [6](#6-container-networking-basics)                                       |
| 10 | Behaves correctly under memory/CPU limits       | [17](#17-resource-limits-and-runtime-memory-behavior)                     |
| 11 | Tolerates dependencies being unavailable (retries) | [12](#12-docker-compose-for-local-environments)                        |
| 12 | Any replica can serve any request               | [25](#25-stateful-pitfalls-for-net-apps-in-containers)                    |

This is essentially the Twelve-Factor App, restated for containers.

---

## 29. Docker to Kubernetes Concept Map

| Docker / Compose                                  | Kubernetes                                                       | Notes                                              |
| ------------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------- |
| Container                                         | Container (inside a **Pod**)                                     | Pod = 1+ containers sharing network namespace     |
| `docker run`                                      | Pod (but you almost never create bare Pods)                      |                                                    |
| Compose `service` with `replicas`                 | **Deployment** (→ ReplicaSet → Pods)                             | Declarative desired state, rolling updates        |
| Compose service name DNS (`redis`)                | **Service** (ClusterIP) + cluster DNS                            | `redis.shop.svc.cluster.local`                     |
| `-p 5000:8080`                                    | Service `type: LoadBalancer` or **Ingress / Gateway API**        | Plus Application Gateway for Containers on Azure  |
| User-defined network isolation                    | Flat pod network + **NetworkPolicy**                             | Default: all pods can talk to all pods            |
| Named volume                                      | **PersistentVolumeClaim** + StorageClass (Azure Disk/Files)      |                                                    |
| `--tmpfs /tmp`                                    | `emptyDir` (`medium: Memory` for RAM)                            |                                                    |
| `--env`, `--env-file`                             | `env`, `envFrom` + **ConfigMap**                                 |                                                    |
| Secrets via env/files                             | **Secret**, or Key Vault via Secrets Store CSI driver            | Prefer Workload Identity to avoid secrets          |
| `HEALTHCHECK`                                     | `livenessProbe`, `readinessProbe`, `startupProbe`                | Dockerfile HEALTHCHECK is ignored                  |
| `--memory`, `--cpus`                              | `resources.requests` and `resources.limits`                      | Requests drive scheduling                          |
| `restart: always`                                 | Built-in: controllers keep Pods running                          | `restartPolicy` for Jobs                           |
| `depends_on`                                      | **No equivalent.** Readiness probes, init containers, retries   | Design for any start order                         |
| One-shot `migrator` service                       | **Job**, or **init container**                                   | Helm hooks / Argo CD sync waves for ordering       |
| Cron in a container                               | **CronJob**                                                      |                                                    |
| `stop_grace_period`                               | `terminationGracePeriodSeconds` + `preStop` hook                |                                                    |
| `--read-only`, `--cap-drop`, `--user`             | Pod/container `securityContext`                                  | Enforced cluster-wide by Pod Security Admission   |
| `--init`                                          | `shareProcessNamespace` or tini in the image                    | Usually: put tini in the image                     |
| `docker logs`                                     | `kubectl logs`                                                   | Container Insights → Log Analytics on AKS          |
| `docker exec`                                     | `kubectl exec`                                                   |                                                    |
| `docker run --network container:x netshoot`       | `kubectl debug --target=x` (ephemeral container)                 |                                                    |
| `docker login` + registry credentials             | `imagePullSecrets`, or kubelet managed identity (`--attach-acr`) |                                                    |
| Compose profiles / override files                 | Kustomize overlays or Helm values per environment                |                                                    |
| `docker compose up`                               | `kubectl apply` / Helm / GitOps (Flux, Argo CD)                  |                                                    |

---

## 30. From Compose to Kubernetes Manifests

A preview, to show that the Compose file was already most of the design. The full treatment belongs in the Kubernetes topic.

```yaml
# Compose (excerpt)
services:
  order-api:
    image: contoso.azurecr.io/order-api:git-3f2c1ab
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__Redis: "redis:6379"
    ports: ["5000:8080"]
    stop_grace_period: 30s
    deploy:
      replicas: 3
      resources:
        limits: { cpus: "1.0", memory: 512M }
```

```yaml
# Kubernetes equivalent (simplified)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
spec:
  replicas: 3                                    # deploy.replicas
  selector:
    matchLabels: { app: order-api }
  template:
    metadata:
      labels: { app: order-api }
    spec:
      terminationGracePeriodSeconds: 30          # stop_grace_period
      securityContext:
        runAsNonRoot: true
        runAsUser: 1654
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: order-api
          image: contoso.azurecr.io/order-api@sha256:<digest>   # pin by digest
          ports:
            - containerPort: 8080
          env:                                   # environment
            - name: ASPNETCORE_ENVIRONMENT
              value: Production
            - name: ConnectionStrings__Redis
              value: redis:6379                  # "redis" is now a k8s Service name
          resources:                             # deploy.resources
            requests: { cpu: 250m, memory: 384Mi }
            limits:   { memory: 512Mi }
          readinessProbe:                        # replaces HEALTHCHECK
            httpGet: { path: /health/ready, port: 8080 }
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
          securityContext:                       # --read-only --cap-drop=ALL
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }     # --tmpfs /tmp
      volumes:
        - name: tmp
          emptyDir: {}
---
apiVersion: v1
kind: Service                                    # name-based DNS + load balancing
metadata:
  name: order-api
spec:
  selector: { app: order-api }
  ports:
    - port: 80
      targetPort: 8080
```

Translation tools exist (`kompose convert`, Aspire's publishers, `azd` for Container Apps), but treat their output as a draft. Writing the first few manifests by hand is the fastest way to learn what each field means.

---

## 31. Azure Hosting Options for Containers

| Option                               | You manage                         | Good for                                                    | Not great for                               |
| ------------------------------------ | ---------------------------------- | ----------------------------------------------------------- | ------------------------------------------- |
| **App Service (Web App for Containers)** | Image only                     | Lift existing web apps into containers; familiar slots, auth | Many microservices, background workers, sidecars beyond basics |
| **Azure Container Instances**        | Image only                         | Short-lived tasks, burst jobs, simple single containers     | Long-running services at scale              |
| **Azure Container Apps**             | Image + app-level config           | Microservices, event-driven workers (KEDA), scale to zero, Dapr, revisions | Need for raw Kubernetes API, custom operators, DaemonSets |
| **Azure Kubernetes Service**         | Image + cluster config + workloads | Full control, complex platforms, multi-team clusters, custom networking/security | Small teams without platform engineering capacity |

A sensible path for teams coming from App Service:

```
 App Service (code)  →  App Service / ACA (containers)  →  AKS (when you need the control)
```

Container Apps is Kubernetes-based (it runs on AKS with KEDA and Envoy under the hood) but hides the cluster. Everything in Parts I–III applies to it directly: same images, same health endpoints, same SIGTERM handling, same env-var config. That makes it a good intermediate step and a useful comparison point when you study AKS.

---

## 32. Production Readiness Checklist

### Image

- [ ] Multi-stage build; runtime stage has no SDK, compilers or package managers
- [ ] Minimal base (chiseled / distroless / slim), pinned by digest, auto-updated by Renovate/Dependabot
- [ ] `.dockerignore` excludes `.git`, `bin/obj`, `node_modules`, `.env`, secrets
- [ ] Dependency restore layers ordered for caching; BuildKit cache mounts in use
- [ ] No secrets in layers, `ENV` or `ARG`; build-time credentials via `--mount=type=secret`
- [ ] Runs as a numeric non-root UID; app files not writable by that UID
- [ ] Exec-form `ENTRYPOINT`/`CMD`; init (tini) where child processes exist
- [ ] OCI labels: source, version, revision
- [ ] Multi-arch if any environment or developer needs arm64

### Application Behaviour

- [ ] Listens on 0.0.0.0 on a port > 1024
- [ ] All config from env/files; same image runs in every environment
- [ ] Handles SIGTERM; drain deadline < orchestrator grace period
- [ ] `/health/live` (process only) and `/health/ready` (dependencies) endpoints
- [ ] Structured JSON logs to stdout; OpenTelemetry traces/metrics via env config
- [ ] Works under realistic memory/CPU limits (load tested); heap settings explicit for Node
- [ ] Works with read-only root filesystem + writable `/tmp`
- [ ] Retries and timeouts on every outbound dependency
- [ ] No local state: Data Protection keys, sessions, uploads, scheduled jobs externalised
- [ ] Forwarded headers configured; no HTTPS redirection inside the container
- [ ] Migrations run as a separate job, not on startup

### Pipeline and Registry

- [ ] Dockerfile linted (hadolint / `docker build --check`)
- [ ] Tests run as part of the build pipeline
- [ ] Image scanned; build fails on fixable critical/high CVEs
- [ ] SBOM and provenance attached
- [ ] Image signed; deployments reference digests
- [ ] Pushes via OIDC/federated identity; pulls via managed identity; ACR admin user disabled
- [ ] Release tags immutable; retention policy purges old dev images
- [ ] Base image rebuilds automated (ACR Tasks trigger or scheduled CI)
- [ ] Production pulls only from your private registry

---

# Part V: Interview Prep

## 33. Interview Questions and Answers

### Beginner

**Q1. What is the difference between an image and a container?**
An image is an immutable, layered filesystem plus metadata (entrypoint, env, user). A container is a running (or stopped) instance of an image with its own writable layer, process, namespaces and cgroup limits. Many containers can run from one image.

**Q2. How is a container different from a VM?**
A VM virtualises hardware and runs its own kernel. A container is an isolated process on the host's kernel using namespaces (visibility) and cgroups (resource limits). Containers start faster and are lighter, but the isolation boundary is weaker because the kernel is shared.

**Q3. CMD vs ENTRYPOINT?**
ENTRYPOINT is the executable that always runs; CMD supplies default arguments (or a default command if there's no ENTRYPOINT). Arguments to `docker run image ...` replace CMD. `--entrypoint` replaces ENTRYPOINT. In Kubernetes, `command` overrides ENTRYPOINT and `args` overrides CMD.

**Q4. COPY vs ADD?**
Both copy from the build context. ADD can also fetch URLs and auto-extract local tar archives. Prefer COPY for predictability; use ADD only when you need those features.

**Q5. What does EXPOSE do?**
Only documents which port the app listens on. Publishing is done with `-p` at runtime (or a Service in Kubernetes).

**Q6. Volume vs bind mount?**
Volumes are managed by Docker, portable, and the right choice for persistent data. Bind mounts map an arbitrary host path, ideal for source code in development, but tie the container to the host's layout and permissions.

**Q7. Why can't my container reach `localhost:5432` where Postgres runs?**
`localhost` inside the container is the container itself. Use the service name on a shared Docker network, or `host.docker.internal` to reach the host.

### Intermediate

**Q8. How do you make Docker builds faster?**
Order layers from least to most frequently changing; copy dependency manifests and restore before copying source; use `.dockerignore`; use BuildKit cache mounts for NuGet/npm; use a remote cache (`--cache-to type=registry|gha, mode=max`) in CI; build stages in parallel via multi-stage dependencies.

**Q9. Why use multi-stage builds?**
To separate the build toolchain from the runtime. The final image contains only runtime and artifacts: smaller, faster to pull, fewer CVEs and less attack surface. Stages can also be targeted for tests (`--target test`).

**Q10. How do you handle secrets during a build, e.g. a private NuGet feed?**
BuildKit secret mounts (`RUN --mount=type=secret,id=nugetconfig ...` with `docker build --secret`). The secret is available to that RUN only and never written to a layer. Never use ARG/ENV for secrets: they persist in image metadata and history.

**Q11. What's the problem with `latest`?**
It's a mutable default tag, not "the newest". Deployments using it are non-reproducible, rollbacks are ambiguous, and nodes may run different images under the same tag. Use immutable version or commit tags and deploy by digest.

**Q12. Explain `depends_on` in Compose and its limits.**
It controls start order and, with conditions, can wait for a healthcheck or a job to complete. It doesn't handle dependencies restarting later, and Kubernetes has no equivalent, so apps must retry connections anyway.

**Q13. How does .NET configuration map to environment variables?**
`__` maps to `:`. `ConnectionStrings__OrdersDb` becomes `ConnectionStrings:OrdersDb`. Env vars override appsettings.json by default in the host builder's provider order.

**Q14. Alpine vs Debian slim vs distroless/chiseled?**
Alpine is tiny but uses musl libc (DNS and native module differences). Slim is glibc-based and compatible with a shell for debugging. Distroless/chiseled remove shell and package manager for a minimal attack surface, at the cost of harder debugging; for .NET, chiseled is Microsoft's recommended runtime base.

### Advanced

**Q15. My container takes exactly 10 seconds to stop. Why?**
The process didn't exit on SIGTERM, so Docker sent SIGKILL after the default 10-second timeout. Causes: shell-form CMD (shell is PID 1 and doesn't forward signals), an entrypoint script without `exec`, or a Node process as PID 1 with no SIGTERM handler. Fix with exec form, `exec "$@"`, signal handlers, or `--init`/tini.

**Q16. A pod/container is OOMKilled but the .NET GC reports the heap well under the limit. What's happening?**
The cgroup limit covers all process memory, not just the managed heap: native allocations, thread stacks, JIT, memory-mapped files. The GC by default uses up to 75% of the limit for the heap; native usage takes the rest and can exceed it. Investigate with `dotnet-counters`/`dotnet-gcdump`/`dotnet-dump`, check for native leaks (unsized buffers, unmanaged libraries), tune `GCHeapHardLimitPercent`, consider Workstation GC or DATAS, or raise the limit.

**Q17. Why might an ASP.NET Core app perform badly with a CPU limit of 0.5?**
`Environment.ProcessorCount` becomes 1, so Server GC has one heap and the thread pool starts small; the CFS quota throttles the process after 50 ms per 100 ms period. Combined with blocking code this causes thread pool starvation and latency spikes. Give at least one full CPU, remove blocking calls, and monitor throttling metrics.

**Q18. Liveness vs readiness: what should each check?**
Liveness: is this process healthy enough to keep (no external dependency checks), failure → restart. Readiness: can it serve traffic now (may include critical dependencies), failure → removed from load balancing. Checking the database in liveness causes cascading restarts during a database blip.

**Q19. How do you debug a chiseled/distroless container that has no shell?**
`docker debug`, or run a toolbox container joined to the target's network and PID namespaces (`--network container:x --pid container:x nicolaka/netshoot`), access its filesystem through `/proc/<pid>/root`, `docker cp` files out, or `nsenter` from the host. In Kubernetes: `kubectl debug` ephemeral containers.

**Q20. How do you secure a container at runtime?**
Non-root numeric user, read-only root filesystem with tmpfs where needed, drop all capabilities, `no-new-privileges`, default seccomp profile, resource limits including PIDs, no privileged mode, no Docker socket mount, minimal published ports bound to specific interfaces. Map each to Kubernetes `securityContext` and Pod Security Standards (restricted).

**Q21. What is image signing and why sign by digest?**
Signing cryptographically attests that an image digest was produced by a trusted identity (cosign keyless via OIDC, or Notation with Key Vault keys on Azure). Tags are mutable pointers, so a signature on a tag would be meaningless once the tag moves; the digest identifies exact content. Admission controllers verify signatures before allowing pods to run.

**Q22. How do you build images for amd64 and arm64 efficiently?**
`docker buildx build --platform linux/amd64,linux/arm64`. Avoid emulating the whole build: use `FROM --platform=$BUILDPLATFORM` for the build stage and cross-compile using `TARGETARCH` (`dotnet publish -a $TARGETARCH`), then copy outputs into a target-platform runtime stage.

**Q23. What changes for an ASP.NET Core app when it runs as several replicas behind an ingress?**
Persist Data Protection keys externally; distributed cache/session (Redis); no local file storage; singleton background jobs need coordination; configure forwarded headers so scheme and client IP are correct; no HTTPS redirection inside the container; SignalR needs a backplane; migrations as a separate job.

### Expert / Kubernetes Bridge

**Q24. Kubernetes removed dockershim. Do Docker-built images still work?**
Yes. Docker builds OCI-compliant images. Kubernetes talks to containerd (or CRI-O) through CRI; dockershim was only an adapter for the Docker Engine API. Docker Engine itself uses containerd, so the runtime path is equivalent.

**Q25. What is a Pod in terms of Linux primitives you know from Docker?**
A group of containers sharing a network namespace (same IP, `localhost`) and optionally IPC/PID namespaces, plus shared volumes. You can emulate it with `docker run --network container:<app>` for a sidecar.

**Q26. How does `depends_on` translate to Kubernetes?**
It doesn't directly. Use readiness probes so traffic only reaches ready pods, init containers for hard prerequisites (e.g. wait for schema), Jobs for migrations (often ordered with Helm hooks or Argo CD sync waves), and retry logic in the application.

**Q27. How do you guarantee the image in production is the one you tested?**
Build once in CI; record the digest; promote that digest by retagging/importing rather than rebuilding; sign it; deploy by digest; enforce signature verification at admission; keep SBOM and provenance attached for audit.

**Q28. Container Apps vs AKS for a team coming from App Service?**
Container Apps gives scale-to-zero, KEDA autoscaling, revisions, Dapr and managed ingress with no cluster to operate: a good default for microservices. AKS when you need the full Kubernetes API: custom controllers/operators, DaemonSets, advanced networking or policy, multi-tenant platform. Both run the same images; the container contract is identical.

**Q29. What would you put in a "golden" base image strategy for an organisation?**
A small set of approved base images (e.g. .NET chiseled, Node slim) mirrored into ACR, rebuilt and scanned on upstream updates, with ACR Tasks triggering downstream app rebuilds; hardened defaults (non-root user, CA certificates, labels); clear deprecation policy; Renovate for digest bumps across repos; and admission policy allowing only images from the internal registry.

**Q30. Walk me through what happens when you run `docker run -p 8080:80 nginx`.**
CLI calls dockerd's REST API. dockerd asks containerd to pull the image if missing (resolve tag → index → platform manifest → layers, verified by digest). containerd prepares an overlayfs snapshot. dockerd creates a network endpoint on the bridge and iptables DNAT rules for port 8080. containerd starts a shim, which calls runc. runc creates namespaces (pid, net, mnt, uts, ipc), applies cgroup limits, capabilities and seccomp, pivots into the root filesystem and execs nginx as PID 1, then exits; the shim stays as the parent and relays stdout/stderr to the log driver.

---

## 34. Command Cheat Sheet

### Containers

```bash
docker run -d --name x -p 127.0.0.1:8080:8080 -e K=V --env-file f.env img:tag
docker run --rm -it --entrypoint sh img:tag
docker ps -a
docker logs -f --tail 100 x
docker exec -it x sh
docker stop -t 30 x && docker rm x
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' x
docker stats --no-stream
docker cp x:/path ./local
docker events --since 10m
docker debug x
```

### Images and Builds

```bash
docker build -t img:tag .
docker build -f path/Dockerfile --target test --build-arg V=1 -t img:test .
docker build --secret id=npmrc,src=$HOME/.npmrc --progress=plain .
docker buildx build --platform linux/amd64,linux/arm64 -t reg/img:tag --push .
docker buildx imagetools inspect reg/img:tag
docker history img:tag
docker images --digests
docker tag img:tag reg/img:tag && docker push reg/img:tag
docker build --check .
```

### Networks and Volumes

```bash
docker network create net && docker network ls && docker network inspect net
docker run --network container:x nicolaka/netshoot
docker volume create v && docker volume ls && docker volume inspect v
docker run -v v:/data -v "$(pwd)":/src:ro --tmpfs /tmp img
```

### Compose

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f svc
docker compose exec svc sh
docker compose run --rm job
docker compose watch
docker compose config
docker compose down        # add -v to remove volumes
```

### Cleanup

```bash
docker system df
docker system prune -a
docker builder prune
docker volume prune
```

### Azure

```bash
az acr login -n contoso
az acr build -r contoso -t app:{{.Run.ID}} .
az acr import -n contoso --source docker.io/library/redis:7-alpine --image mirror/redis:7-alpine
az acr repository show-tags -n contoso --repository app -o table
az aks update -g rg -n aks --attach-acr contoso
dotnet publish --os linux --arch x64 /t:PublishContainer -p ContainerRegistry=contoso.azurecr.io
```

### Security and Supply Chain

```bash
docker run --read-only --tmpfs /tmp --cap-drop=ALL --security-opt no-new-privileges:true --user 1654 img
trivy image --severity HIGH,CRITICAL --exit-code 1 img:tag
docker scout cves img:tag
docker buildx build --sbom=true --provenance=mode=max --push -t reg/img:tag .
cosign sign reg/img@sha256:<digest>
```

---

**Next topic:** Kubernetes — Pods, Deployments, Services, Ingress/Gateway, probes and resources in depth, configuration and secrets, autoscaling (HPA/KEDA), AKS networking and identity, Helm/Kustomize, GitOps, and policy enforcement. Everything in this handbook is the foundation it builds on.
