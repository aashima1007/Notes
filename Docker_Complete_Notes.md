# Docker — Complete Course Notes
*(Based on "TechWorld with Nana" Docker Course, expanded with additional technical detail)*

---

## Table of Contents
1. [What is Docker & What Problem Does It Solve](#1-what-is-docker--what-problem-does-it-solve)
2. [Images vs Containers vs Repositories](#2-images-vs-containers-vs-repositories)
3. [Docker vs Virtual Machines](#3-docker-vs-virtual-machines)
4. [Installing Docker](#4-installing-docker)
5. [Core Docker CLI Commands](#5-core-docker-cli-commands)
6. [Debugging & Inspecting Containers](#6-debugging--inspecting-containers)
7. [Docker Networking](#7-docker-networking)
8. [Full Dev-to-Prod Workflow Overview](#8-full-dev-to-prod-workflow-overview)
9. [Local Development with Containers (Demo)](#9-local-development-with-containers-demo)
10. [Docker Compose](#10-docker-compose)
11. [Dockerfile — Building Custom Images](#11-dockerfile--building-custom-images)
12. [Private Docker Registries (AWS ECR)](#12-private-docker-registries-aws-ecr)
13. [Deploying the Containerized App](#13-deploying-the-containerized-app)
14. [Docker Volumes — Data Persistence](#14-docker-volumes--data-persistence)
15. [Cheat Sheet — All Commands at a Glance](#15-cheat-sheet--all-commands-at-a-glance)
16. [Where to Go Next](#16-where-to-go-next)

---

## 1. What is Docker & What Problem Does It Solve

### 1.1 The Container Concept
A **container** is a way of packaging an application together with everything it needs to run:
- Application code
- Runtime dependencies (libraries, binaries)
- Configuration files/environment variables

This package is:
- **Portable** — can be moved between machines, environments, and teams (dev → QA → ops) exactly as-is.
- **Isolated** — runs in its own sandboxed environment (own filesystem, process space, network namespace) so it doesn't clash with anything else on the host.

### 1.2 Containers Live in a Repository
Because containers (technically **images**, see §2) are portable artifacts, they need a place to be stored and shared — a **container/image repository**:
- **Private repositories** — company/organization-owned, e.g. AWS ECR, GCP Artifact Registry, Azure ACR, Harbor, GitLab Container Registry, Nexus, JFrog Artifactory.
- **Public repository — Docker Hub** (`hub.docker.com`) — hosts 100,000+ official and community images (e.g., `postgres`, `nginx`, `redis`, `node`, `jenkins`).

### 1.3 Problem #1 Solved: Local Development Setup
**Before Docker:**
- Every developer manually installs each service (DB, message queue, etc.) directly on their OS.
- Install steps differ per OS (Windows/macOS/Linux).
- Multi-step installs → higher chance of human error.
- For *N* dependent services, setup must be repeated *N* times per machine.

**With Docker:**
- Each service already exists as a pre-built image in a repository.
- Starting a service is a **single Docker command**, identical across all operating systems.
- No conflicting versions on the host — different versions of the same service can run simultaneously in separate containers.

### 1.4 Problem #2 Solved: Deployment
**Traditional deployment:**
```
Dev Team --> artifact + written setup instructions --> Ops Team --> manual install/config on server
```
Issues:
- Manual OS-level installs risk dependency conflicts between multiple services on one host.
- Miscommunication between Dev and Ops (missing steps, misinterpreted instructions) causes back-and-forth delays.

**Containerized deployment:**
```
Dev Team --> Docker image (app + deps + config, all encapsulated) --> pushed to repo --> Ops pulls & runs
```
- No environment-specific configuration needed on the server.
- The **only prerequisite** on the server is having the Docker runtime installed (a one-time setup).

---

## 2. Images vs Containers vs Repositories

This is one of the most commonly confused pairs of terms in Docker.

| Term | Definition |
|---|---|
| **Image** | The **artifact** — a read-only, immutable package containing the app, its dependencies, and configuration. Analogous to a class or a "recipe." Lives in a repository when not running. |
| **Container** | A **running instance** of an image. Analogous to an object/instance of a class. Provides the runtime environment: virtual filesystem, environment variables, network port bindings. |
| **Repository** | Storage location for images (public: Docker Hub; private: ECR/ACR/etc.). |

> **Rule of thumb:** If it's not running, it's an **image**. Once you start it, it becomes a **container**.

### 2.1 Image Layers
- Images are composed of **stacked, read-only layers**.
- Most images are based on a minimal Linux distribution at the base — commonly **Alpine Linux** (~5 MB) to keep image size small.
- On top of the base OS layer sit intermediate layers, then the application layer, then configuration.
- **Layer caching**: When pulling/pushing/building an updated version of an image, only the **changed layers** are transferred — identical layers are reused. This drastically speeds up repeated pulls/pushes/builds.
- A running container adds one final **writable layer** on top of the stacked read-only image layers (copy-on-write). This is why container data disappears by default when the container is removed — the writable layer is destroyed with it (see §14, Volumes).

### 2.2 Image Tags
- Tags identify **versions** of an image, e.g. `postgres:9.6`, `postgres:13.4`.
- `latest` is the default tag applied when none is specified — **not guaranteed to be the newest stable version in production; always pin explicit versions in real deployments.**
- Naming convention (registry): `registry-domain/repository-or-image-name:tag`
  - Docker Hub allows a shorthand omitting the default registry domain (`docker.io/library/`) — e.g. `postgres:9.6` really means `docker.io/library/postgres:9.6`.
  - Private registries require the **full path**, e.g.:
    ```
    <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.0
    ```

---

## 3. Docker vs Virtual Machines

### 3.1 OS Architecture Refresher
An operating system has two layers:
1. **Kernel** — talks directly to hardware (CPU, memory, disk, network).
2. **Application layer** — everything built on top of the kernel (shell, GUI, installed apps).

### 3.2 What Each Technology Virtualizes

| | Docker | Virtual Machine |
|---|---|---|
| Virtualizes | Only the **application layer** | The **entire OS** (application layer + own kernel) |
| Uses host kernel? | Yes (shares host kernel) | No (ships/boots its own kernel) |
| Image size | MBs | GBs |
| Startup speed | Seconds (no kernel boot) | Minutes (full OS boot) |
| Cross-OS compatibility | Limited — a Linux-based image needs kernel compatibility with the host | Can run any guest OS on any host (via hypervisor) |
| Isolation strength | Process-level isolation (namespaces/cgroups) | Full hardware-level isolation |

### 3.3 The Compatibility Problem
- A Linux-based Docker image isn't natively compatible with a Windows or macOS kernel.
- This affected **Windows versions below 10** and **older macOS versions**.
- **Workaround: Docker Toolbox** — installs a lightweight VM (originally boot2docker on VirtualBox) to bridge an incompatible host with Linux containers.
- Modern Docker Desktop (Windows/macOS) now uses a **lightweight Linux VM** (e.g., via WSL2 on Windows, or a hypervisor VM on macOS) transparently under the hood — this is still true today, since macOS/Windows kernels can't run Linux containers natively.

---

## 4. Installing Docker

### 4.1 Editions
- **Docker Community Edition (CE)** — free, sufficient for learning/most use cases.
- **Docker Enterprise Edition (EE)** — paid, adds enterprise support/features.

### 4.2 Prerequisites (Mac/Windows)
- Check the OS/hardware minimum requirements on Docker's official docs.
- **Windows**: Docker Desktop natively requires **Windows 10/11** (Pro/Enterprise/Education originally required Hyper-V; modern Docker Desktop uses **WSL2**).
  - **Virtualization must be enabled** in BIOS/UEFI — check via Task Manager → Performance → CPU → Virtualization status.
- **Mac**: Check chip type (Intel vs Apple Silicon) and macOS version compatibility. Minimum ~4 GB RAM recommended.

### 4.3 macOS Installation
1. Download the **stable channel** `.dmg` from Docker's official site.
2. Double-click → drag Docker.app into Applications.
3. Launch Docker — the whale icon appears in the menu bar; click it to check status/preferences.
4. Docker installs the full package: Docker Engine, Docker CLI, Docker Compose.
5. **Note**: If multiple user accounts are used on the same Mac, quit Docker before switching accounts to avoid conflicts.

### 4.4 Windows Installation
1. Confirm Windows version compatibility and that **virtualization is enabled**.
2. Download and run the Windows installer (stable channel).
3. Follow the installation wizard.
4. Docker does **not auto-start** after install — manually launch "Docker Desktop" from the Start menu.
5. Confirm the whale icon shows "Docker Desktop is running."

### 4.5 Linux Installation
Linux installation differs by distribution (Ubuntu, Debian, Fedora, CentOS) and version, but the general flow is:

1. **Check OS requirements** for your specific distro/version.
2. **(Optional)** Uninstall old versions.
3. **Set up Docker's repository:**
   ```bash
   sudo apt-get update
   sudo apt-get install ca-certificates curl gnupg
   # Add Docker's official GPG key
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   # Add the repository to Apt sources
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
     https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
     sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt-get update
   ```
4. **Install Docker Engine:**
   ```bash
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
   ```
   To install a specific version:
   ```bash
   apt-cache madison docker-ce           # list available versions
   sudo apt-get install docker-ce=<VERSION_STRING>
   ```
5. **Verify installation:**
   ```bash
   sudo docker run hello-world
   ```
6. **(Recommended, not in original video)** Add your user to the `docker` group to avoid needing `sudo` every time:
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

**Installation methods available (in order of recommendation):**
1. ✅ Install from Docker's official repository (recommended — easy updates/maintenance).
2. ⚠️ Manual `.deb`/`.rpm` package install (harder to maintain versions).
3. ⚠️ Convenience/automated install script — fine for quick testing, **not recommended for production**.

### 4.6 Docker Toolbox (Legacy Hosts)
For systems that can't run Docker natively (old Windows/macOS):
- Docker Toolbox bundles: Docker CLI, Docker Machine, Docker Compose + **Oracle VirtualBox**.
- Install via installer wizard (defaults are fine).
- Launch via the **Docker QuickStart Terminal**.
- Verify with `docker run hello-world`.

---

## 5. Core Docker CLI Commands

### 5.1 Pulling & Running Images
```bash
docker pull <image>[:<tag>]          # Download image only
docker run <image>[:<tag>]           # Pull (if not local) + start + attach to terminal
docker run -d <image>[:<tag>]        # Run in DETACHED mode (background), returns container ID
docker run --name <custom_name> <image>   # Assign a custom, memorable container name
docker run -p <host_port>:<container_port> <image>  # Bind/publish a port
```

**Example:**
```bash
docker run -d --name redis_older -p 6000:6379 redis:4.0
docker run -d --name redis_latest -p 6001:6379 redis:latest
```

### 5.2 Why Port Binding Matters
- A container's internal port (e.g., Redis's default `6379`) is isolated inside its own virtual network namespace.
- To reach it from the host (or outside world), you must **bind/publish** a host port to the container port: `-p <host_port>:<container_port>`.
- Two containers **can** listen on the *same* internal port simultaneously as long as they're bound to **different host ports** — no conflict.
- Attempting to bind two containers to the *same host port* → `Error: port is already allocated`.

### 5.3 Listing, Stopping, Starting, Removing
```bash
docker ps                 # List RUNNING containers
docker ps -a               # List ALL containers (running + stopped)
docker images              # List all local images
docker stop <container_id_or_name>    # Gracefully stop a running container
docker start <container_id_or_name>   # Restart a previously stopped container
docker restart <container_id_or_name> # Stop + start in one command
docker rm <container_id_or_name>      # Remove a stopped container
docker rmi <image_id_or_name:tag>     # Remove an image (container using it must be removed first)
```

> **`docker run` vs `docker start`:**
> - `docker run` = create a **brand-new container** from an **image** (accepts all config flags: `-p`, `-e`, `--name`, `--network`, etc.)
> - `docker start` = **restart an existing, stopped container**, re-using the config it was originally created with. No image or flags needed — just the container ID/name.

### 5.4 Cleanup Commands (Modern Additions)
```bash
docker container prune     # Remove all stopped containers
docker image prune         # Remove dangling (untagged) images
docker image prune -a      # Remove all unused images
docker system prune -a --volumes   # Nuke everything unused: containers, images, networks, volumes
```

---

## 6. Debugging & Inspecting Containers

```bash
docker logs <container_id_or_name>          # View full logs
docker logs -f <container_id_or_name>       # Stream/follow logs live (like `tail -f`)
docker logs --tail 50 <container>           # View last 50 lines
docker exec -it <container_id_or_name> bash # Get an interactive terminal INSIDE the container
docker exec -it <container_id_or_name> sh   # Use `sh` if `bash` isn't installed (common on Alpine-based images)
```

Once inside via `exec`:
```bash
pwd            # current directory inside container's virtual filesystem
env            # print all environment variables (verify config was set correctly)
exit           # leave the container's shell, return to host
```

> **Tip**: Minimal/Alpine-based images often lack common Linux tools (e.g., `curl`, `bash`) to keep image size small — use `sh` and be prepared for a limited toolset.

### 6.1 Other Useful Inspection Commands (bonus, not in original video)
```bash
docker inspect <container_id>       # Full JSON metadata: network, mounts, env, config
docker stats                        # Live CPU/memory/network usage per container
docker top <container_id>           # Processes running inside a container
docker cp <container_id>:/path /host/path   # Copy files out of a container (or vice versa)
docker diff <container_id>          # Show filesystem changes vs. the base image
```

---

## 7. Docker Networking

- Docker automatically creates a few default networks (`bridge`, `host`, `none`) — view with:
  ```bash
  docker network ls
  ```
- Containers on the **same custom Docker network** can communicate using just the **container name** as the hostname — no need for `localhost` or IP addresses, and no need to expose ports externally for inter-container traffic.
- Containers on the host (outside Docker), such as a Node.js app run natively, must connect via `localhost:<published_port>`.

**Creating and using a custom network:**
```bash
docker network create mongo-network
docker network ls

docker run -d -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb \
  --net mongo-network \
  mongo

docker run -d -p 8081:8081 \
  -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password \
  --net mongo-network \
  --name mongo-express \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  mongo-express
```
Here, `ME_CONFIG_MONGODB_SERVER=mongodb` works **only because** both containers share `mongo-network` — `mongodb` resolves via Docker's internal DNS to the container's IP.

> **Default Docker network driver = `bridge`.** For multi-host container communication (e.g., Docker Swarm clusters), an `overlay` network driver would be used instead — outside the scope of single-host Docker Compose.

---

## 8. Full Dev-to-Prod Workflow Overview

Typical real-world flow that Docker fits into:

```
[Local Dev]                     [CI Server, e.g. Jenkins]                [Private Registry]        [Dev/Prod Server]
JS app + Mongo container   -->  git push triggers build            -->  push image           -->  pull image
(docker run mongo)              npm build → docker build            (docker push)                  (docker-compose up)
                                 → produces app Docker image
```

Step by step:
1. **Local development**: Developer runs dependency services (e.g., MongoDB) as containers instead of installing them natively; connects the app to them.
2. **Commit & push**: Code (including `Dockerfile` and `docker-compose.yml`) is pushed to version control (Git).
3. **CI pipeline (e.g., Jenkins)**: Builds the app (`npm install`/`npm run build`), then builds a **Docker image** from it using the `Dockerfile`.
4. **Push to private registry**: The built image is pushed to a company-private repository (so it's not public).
5. **Deploy to a server**: A dev/staging/prod server logs in to the registry, pulls the custom app image + any public dependency images (e.g., Mongo from Docker Hub), and starts them all together — typically via **Docker Compose**.
6. **Testing/QA**: Testers or other developers access the deployed environment to validate the app.

---

## 9. Local Development with Containers (Demo)

**Scenario:** A simple Node.js + HTML/JS frontend app that needs a database, backed by MongoDB + a Mongo Express admin UI, all run as Docker containers instead of installed natively.

### 9.1 Why Two Containers (Mongo + Mongo Express)?
- **MongoDB container**: the actual database engine.
- **Mongo Express container**: a web-based **admin UI** for MongoDB, sparing you from writing raw Mongo shell commands to inspect data.

### 9.2 Steps
1. Pull both images:
   ```bash
   docker pull mongo
   docker pull mongo-express
   ```
2. Create a shared network:
   ```bash
   docker network create mongo-network
   ```
3. Run MongoDB with root credentials and attach it to the network (see §7 for exact command).
4. Run Mongo Express, pointing `ME_CONFIG_MONGODB_SERVER` at the Mongo container's **name** (`mongodb`), on the same network.
5. Access Mongo Express UI at `http://localhost:8081`, create a database (e.g., `user-account`) and a collection (e.g., `users`).
6. In the Node.js app code, connect using the **MongoClient** with a connection URI:
   ```js
   const MongoClient = require('mongodb').MongoClient;
   const url = 'mongodb://admin:password@mongodb:27017'; // 'mongodb' = container name, works only when app itself runs INSIDE the same docker network
   // If Node app runs natively on host (not containerized yet):
   // const url = 'mongodb://admin:password@localhost:27017';
   ```
7. The app performs `insert`/`update`/`find` queries against the `users` collection; changes are visible live in Mongo Express and in `docker logs mongodb`.

> ⚠️ **Security note (addition):** Hardcoding root/admin DB credentials directly in application source code (as done for demo purposes) is **not safe for real projects**. Use environment variables injected via Docker Compose / `.env` files / secrets managers instead, and avoid using the DB root user for application-level connections — create a scoped, least-privilege user instead.

---

## 10. Docker Compose

### 10.1 Why Compose?
Running multiple containers manually via long `docker run` commands with many flags is tedious and error-prone, especially as the number of services grows. **Docker Compose** lets you define your entire multi-container application declaratively in a single YAML file.

### 10.2 Anatomy of a `docker-compose.yaml`
```yaml
version: '3'
services:
  mongodb:
    image: mongo
    ports:
      - 27017:27017
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password

  mongo-express:
    image: mongo-express
    ports:
      - 8081:8081
    environment:
      - ME_CONFIG_MONGODB_ADMINUSERNAME=admin
      - ME_CONFIG_MONGODB_ADMINPASSWORD=password
      - ME_CONFIG_MONGODB_SERVER=mongodb
```

**Key structural points:**
- `services:` lists each container to be created; each key (e.g. `mongodb`) becomes the container's **service name**, usable as a hostname by other services on the same Compose network.
- **No manual network creation needed** — Compose automatically creates a dedicated network (named `<projectfolder>_default`) and attaches all services to it, enabling name-based communication out of the box.
- `depends_on:` can be added to control startup order (though it only waits for the container to *start*, not necessarily be *ready* — for true readiness checks use `healthcheck:` blocks or retry logic in the app).

### 10.3 Compose Commands
```bash
docker-compose -f <file>.yaml up          # Create & start all services (foreground)
docker-compose -f <file>.yaml up -d       # Start in detached mode
docker-compose -f <file>.yaml down        # Stop & remove containers AND the auto-created network
docker-compose -f <file>.yaml logs -f     # Follow logs from all services
docker-compose -f <file>.yaml ps          # List services status
```
> Modern Docker ships Compose as a CLI plugin: `docker compose` (no hyphen) is now the preferred invocation over the legacy standalone `docker-compose` binary, though both often still work.

### 10.4 Important Behavior Notes
- `docker-compose down` removes containers **and** the network — next `up` recreates both from scratch.
- **By default, container data is NOT persisted** across `down`/`up` cycles (no volumes defined yet) — this is solved in §14.

---

## 11. Dockerfile — Building Custom Images

### 11.1 Purpose
A **Dockerfile** is the blueprint/recipe for building your own custom Docker image — e.g., packaging your application code together with its runtime.

### 11.2 Core Dockerfile Instructions

| Instruction | Purpose | Executes on... |
|---|---|---|
| `FROM <image>:<tag>` | Base image to build on top of (must be the first instruction) | — |
| `ENV <KEY>=<value>` | Set environment variable(s) inside the image | Container |
| `RUN <linux_command>` | Execute a command **during the build** (e.g., install packages, create directories) | Container's build layer |
| `COPY <src> <dest>` | Copy files from the **host** (build context) into the image | **Host → Image** (only instruction bridging host and image at build time) |
| `WORKDIR <path>` | Set the working directory for subsequent instructions (best practice, not covered in transcript) | Container |
| `EXPOSE <port>` | Documents which port the container listens on (metadata only — doesn't actually publish it; still need `-p` at runtime) | — |
| `CMD ["executable", "arg1"]` | The **default command** executed when a container starts from this image (**only one CMD per Dockerfile** — last one wins if multiple are specified) | Container (runtime) |
| `ENTRYPOINT` | Similar to CMD but harder to override at `docker run` time; often combined with CMD for default args (not in transcript, added for completeness) | Container (runtime) |

### 11.3 Example Dockerfile
```dockerfile
FROM node:13-alpine

ENV MONGO_DB_USERNAME=admin \
    MONGO_DB_PWD=password

RUN mkdir -p /home/app

COPY ./app /home/app

CMD ["node", "/home/app/server.js"]
```

**Key clarifications from the video:**
- `RUN` and `CMD`/`ENTRYPOINT` execute **inside the container's environment**, never touching the host.
- `COPY` is the one instruction that reaches from the **host filesystem into the image** at build time.
- `RUN` vs `CMD`: A Dockerfile can have **many `RUN`** instructions (each adds a build-time layer), but only **one effective `CMD`** — it defines the container's entry-point process.
- Every official image on Docker Hub is itself built from its own Dockerfile, which is often based on an even lower-level image (e.g., `node:13-alpine` → based on `alpine:3.10`). This creates a **layered chain of images**.
- The file **must be named exactly `Dockerfile`** (capital D, no extension) for default tooling to detect it automatically (a custom name can be used with `docker build -f <name> .`).

### 11.4 Building & Running a Custom Image
```bash
docker build -t my-app:1.0 .
#              ^tag/name    ^path to build context (folder containing the Dockerfile)

docker images                     # confirm the image now exists
docker run my-app:1.0             # run in foreground
docker run -d my-app:1.0          # run in detached mode
```

**Rebuilding after changes:** Docker images are **immutable** — you cannot edit a built image in place. Any change to the Dockerfile or the app source requires a full rebuild:
```bash
docker stop <old_container_id>
docker rm <old_container_id>
docker rmi my-app:1.0
docker build -t my-app:1.0 .
```
> Modern Docker also supports simply building a new tag (`my-app:1.1`) without deleting the old one — preserving version history locally, which is generally the better practice (see §11.5/12).

### 11.5 Best Practice: Only Copy What's Needed
- Avoid `COPY . .` copying unnecessary files (Dockerfile itself, compose files, `.git`, `node_modules` from host, etc.) into the final image.
- Use a dedicated `app/` subfolder holding only production-necessary files, and add a **`.dockerignore`** file (not covered in the transcript, but standard practice) to exclude junk:
  ```
  node_modules
  .git
  Dockerfile
  docker-compose.yaml
  *.md
  ```
- For real applications, build the artifact (e.g., compiled JS bundle) first, then `COPY` only that artifact into the image — rather than raw source and dev dependencies.

---

## 12. Private Docker Registries (AWS ECR)

### 12.1 Why a Private Registry?
Public Docker Hub images are fine for open-source dependencies (Mongo, Redis, etc.), but **your own proprietary application image** should be stored privately.

Options: **AWS ECR**, Azure Container Registry, Google Artifact Registry, Docker Hub (private repos), Nexus, JFrog Artifactory, self-hosted registry (`registry:2` image), GitLab/GitHub Container Registry.

### 12.2 AWS ECR Specifics
- Service: **Elastic Container Registry (ECR)**.
- **One repository per image name** on ECR (unlike some registries where one repo can hold many different image names) — each repo then holds multiple **tags/versions** of that single image.
- ECR supports up to **1,000 image tags per repository** (per the video; check current AWS limits, as service quotas can change).

### 12.3 Naming Convention
```
<registry_domain>/<repository_name>:<tag>
```
Example:
```
<aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.0
```
- Docker Hub's shorthand (e.g., `mongo:latest`) is actually shorthand for `docker.io/library/mongo:latest` — private registries require the **full explicit path** since there's no default assumed registry.

### 12.4 Authenticating & Pushing
```bash
# 1. Authenticate to the registry (AWS CLI generates a docker login command under the hood)
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com

# 2. Tag your local image to match the registry's required naming
docker tag my-app:1.0 <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.0

# 3. Push the image
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.0
```
- `docker tag` doesn't duplicate image data — it just adds another **name/reference** pointing to the same underlying image layers.
- `docker login` is a **one-time step** per session/host — subsequent pushes/pulls to the same registry don't require re-authenticating (until the token/session expires).
- Only **changed layers** are uploaded on subsequent pushes of new versions — identical base layers are skipped.

### 12.5 Multiple Versions
```bash
docker build -t my-app:1.1 .
docker tag my-app:1.1 <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.1
docker push <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.1
```
Now the ECR repo holds both `1.0` and `1.1`, giving you a rollback-capable version history — critical for production deployments.

---

## 13. Deploying the Containerized App

Simulating a dev/staging server pulling everything needed to run the full application:

```yaml
version: '3'
services:
  my-app:
    image: <aws_account_id>.dkr.ecr.<region>.amazonaws.com/my-app:1.0
    ports:
      - 3000:3000

  mongodb:
    image: mongo
    ports:
      - 27017:27017
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password

  mongo-express:
    image: mongo-express
    ports:
      - 8081:8081
    environment:
      - ME_CONFIG_MONGODB_ADMINUSERNAME=admin
      - ME_CONFIG_MONGODB_ADMINPASSWORD=password
      - ME_CONFIG_MONGODB_SERVER=mongodb
```

Deployment steps on the target server:
```bash
# 1. Log in to the private registry (needed to pull the private "my-app" image;
#    NOT needed for public Mongo/Mongo Express images)
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <registry_domain>

# 2. Ensure docker-compose.yaml is present on the server

# 3. Start everything
docker-compose -f docker-compose.yaml up -d
```

**Critical code change required:** Inside the app, any internal service host reference must switch from `localhost` to the **service/container name** defined in Compose (e.g., `mongodb` instead of `localhost`), because the app itself is now running **inside** the same Docker network as its dependencies — enabling name-based DNS resolution and removing the need to even specify a port explicitly if using default routing within the network.

---

## 14. Docker Volumes — Data Persistence

### 14.1 The Problem
Containers have their own **virtual/ephemeral filesystem**. When a container is removed or recreated (e.g., via `docker-compose down && up`, or simply deleting and rebuilding), **all data written inside that filesystem is lost** — it reverts to the state baked into the image.

This is a serious problem for **stateful services** like databases.

### 14.2 The Solution — Volumes
A **volume** creates a persistent link between a directory on the **host's physical filesystem** and a directory inside the **container's virtual filesystem**.
- Writes inside the container are mirrored to the host directory (and vice-versa).
- When the container restarts (even from a completely fresh container instance), it re-mounts the same host directory → data is repopulated automatically.

### 14.3 Types of Docker Volumes

| Type | How it's defined | Host path control | Use case |
|---|---|---|---|
| **Host volume (bind mount)** | `-v /host/path:/container/path` | You choose the exact host path | Fine-grained control, e.g., mounting source code for live-reload in dev |
| **Anonymous volume** | `-v /container/path` (no host side specified) | Docker auto-generates a random path under `/var/lib/docker/volumes/` | Quick, throwaway persistence; hard to reference later since it has no name |
| **Named volume** | `-v <volume_name>:/container/path` | Docker manages the storage location, but it's referenceable **by name** | **Recommended for production** — easy to reference, backup, and manage via `docker volume` commands |

### 14.4 Creating Volumes via `docker run`
```bash
docker run -v mongo-data:/data/db mongo
```

### 14.5 Creating Volumes via Docker Compose
```yaml
version: '3'
services:
  mongodb:
    image: mongo
    ports:
      - 27017:27017
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password
    volumes:
      - mongo-data:/data/db

  mongo-express:
    image: mongo-express
    ports:
      - 8081:8081
    environment:
      - ME_CONFIG_MONGODB_ADMINUSERNAME=admin
      - ME_CONFIG_MONGODB_ADMINPASSWORD=password
      - ME_CONFIG_MONGODB_SERVER=mongodb

volumes:
  mongo-data:
    driver: local
```

**Structure notes:**
- Top-level `volumes:` block (same indentation level as `services:`) declares all named volumes used anywhere in the file.
- `driver: local` tells Docker to manage the physical storage location on the local host filesystem.
- Under each service's `volumes:` list, map `<volume_name>:<container_path>`.
- The **same named volume** can be mounted into **multiple containers** (at the same or different container paths) — useful for sharing data between services.

### 14.6 Default Data Directories for Common Databases
| Database | Default data path inside container |
|---|---|
| MongoDB | `/data/db` |
| PostgreSQL | `/var/lib/postgresql/data` |
| MySQL | `/var/lib/mysql` |
| Redis (if persistence enabled) | `/data` |

### 14.7 Where Volumes Live on the Host

| OS | Path |
|---|---|
| Linux | `/var/lib/docker/volumes/` |
| Windows | `C:\ProgramData\docker\volumes\` |
| macOS | Inside Docker Desktop's internal lightweight Linux VM at `/var/lib/docker/volumes/` (not directly visible on the Mac's own filesystem — must access it by opening a shell **inside** that VM) |

**Accessing the VM shell on macOS/Windows (Docker Desktop) to inspect volumes directly (advanced/legacy technique — modern Docker Desktop offers a GUI volume browser instead):**
```bash
docker run -it --privileged --pid=host justincormack/nsenter1
# or (older approach referenced in the video)
screen ~/Library/Containers/com.docker.docker/Data/vms/0/tty
```
> ⚠️ This low-level VM-shell technique is largely obsolete now — **Docker Desktop's UI (Volumes tab)** and `docker run --rm -v <volume>:/data -it alpine sh` are simpler, modern ways to inspect volume contents.

### 14.8 Volume Management Commands (addition, useful in practice)
```bash
docker volume ls                     # List all volumes
docker volume inspect <volume_name>  # Show mountpoint & metadata
docker volume rm <volume_name>       # Delete a specific volume
docker volume prune                  # Remove all unused (dangling) volumes
```

### 14.9 Verifying Persistence
```bash
docker-compose down          # containers + network removed, volume PERSISTS (not removed by default)
docker-compose up -d         # containers recreated, volume re-attached → data still present
```
> `docker-compose down -v` **will** additionally delete named volumes — be careful with this flag in production.

---

## 15. Cheat Sheet — All Commands at a Glance

```bash
# IMAGES
docker pull <image>:<tag>
docker images
docker rmi <image>
docker build -t <name>:<tag> <path_to_dockerfile_dir>
docker tag <local_image> <registry>/<repo>:<tag>
docker push <registry>/<repo>:<tag>
docker login <registry>

# CONTAINERS
docker run [-d] [-p host:container] [-e KEY=VAL] [--name X] [--net N] <image>
docker ps
docker ps -a
docker start <container>
docker stop <container>
docker restart <container>
docker rm <container>

# DEBUGGING
docker logs [-f] <container>
docker exec -it <container> bash   # or sh
docker inspect <container>
docker stats

# NETWORKS
docker network create <name>
docker network ls
docker network inspect <name>

# VOLUMES
docker volume create <name>
docker volume ls
docker volume inspect <name>
docker volume rm <name>
docker volume prune

# COMPOSE
docker-compose -f <file>.yaml up [-d]
docker-compose -f <file>.yaml down [-v]
docker-compose -f <file>.yaml logs -f
docker-compose -f <file>.yaml ps

# CLEANUP
docker system prune -a --volumes
```

---

## 16. Where to Go Next

Once comfortable with single-host Docker + Compose, the natural next step for managing **many containers across many servers** is **container orchestration**:
- **Kubernetes (K8s)** — the de-facto industry-standard orchestrator; handles scheduling, scaling, self-healing, service discovery, rolling updates, and secrets management across a cluster of machines.
- **Docker Swarm** — Docker's own simpler, built-in orchestration mode (lower learning curve than K8s, less commonly used in large-scale production today).
- Related ecosystem tools worth exploring afterward: **Helm** (Kubernetes package manager), **CI/CD pipelines** (Jenkins, GitHub Actions, GitLab CI) integrating image build/push/deploy steps, and **container security scanning** (Trivy, Docker Scout).

---

### Quick Recap: Key Concepts
- **Image** = immutable artifact; **Container** = running instance of an image.
- Docker virtualizes only the **application layer**, sharing the host kernel → smaller, faster than VMs.
- **Dockerfile** → blueprint to build custom images (`FROM`, `RUN`, `COPY`, `ENV`, `CMD`).
- **Docker Compose** → declarative multi-container orchestration on a single host, with automatic networking.
- **Volumes** → the only way to persist container data across restarts/recreations.
- **Private registries** (e.g., AWS ECR) → store proprietary images; require explicit `docker login`, `tag`, and full registry-path naming.
