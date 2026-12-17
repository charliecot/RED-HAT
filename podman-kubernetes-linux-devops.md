# Linux DevOps Handbook: Podman, Containers and Kubernetes

**Audience:** Docker Desktop users moving to Linux administration and DevOps. Primary examples: RHEL, AlmaLinux, Rocky Linux and Fedora; Ubuntu differences included. Run commands in Bash unless marked otherwise. Examples target a local lab, not a hardened production environment. Options vary by installed version; use the help commands provided to discover every supported flag.

## 1. Understand the ecosystem

| Tool | Purpose | Windows/Docker equivalent |
|---|---|---|
| Podman | Build and run OCI containers, manage pods | Docker CLI/Engine |
| Podman Desktop | Graphical container management | Docker Desktop |
| Buildah | Build OCI images, including without a Dockerfile | Docker build/BuildKit |
| Skopeo | Inspect and transfer registry images without running them | Docker pull/push/manifest (partly) |
| Compose | Multi-container application definition | Docker Compose |
| containerd / CRI-O | Kubernetes-compatible runtime through CRI | Runtime inside Docker Desktop Kubernetes |
| crun / runc | Low-level OCI runtime | runc |
| kubectl | Kubernetes API client | kubectl on Windows |
| kind / minikube / K3s | Local or lightweight Kubernetes clusters | Docker Desktop Kubernetes |
| Helm | Kubernetes package manager | No direct Docker equivalent |
| K9s / Headlamp | Terminal / graphical Kubernetes management | Kubernetes dashboard |

An image is a packaged filesystem and metadata. A container is an isolated process created from an image. A registry distributes images. A volume keeps data beyond a container's lifetime. A pod groups containers sharing a network namespace and other selected resources. Kubernetes reconciles declared desired state across nodes. Podman is not itself a Kubernetes CRI runtime; use containerd or CRI-O for a conventional Kubernetes cluster.

## 2. Installation and environment

### RHEL family

```bash
cat /etc/os-release
sudo dnf install container-tools
# Or install separately when available:
sudo dnf install podman buildah skopeo
sudo dnf install git curl jq bash-completion
podman --version
podman info --debug
rpm -q podman buildah skopeo
dnf info podman
```

On Fedora, install the individual packages if the metapackage is unavailable. RHEL may require enabled subscription repositories. Optional packages (availability varies): `podman-compose`, `podman-docker`, `fuse-overlayfs`, `passt`, `slirp4netns`, `cockpit-podman`. Do not install `podman-docker` over an existing Docker CLI without checking conflicts; it provides Docker-compatible command invocation, not complete Docker compatibility.

### Ubuntu

```bash
sudo apt update
sudo apt install podman buildah skopeo uidmap fuse-overlayfs git curl jq bash-completion
apt policy podman
```

### Rootless versus rootful

Use normal-user Podman for development. `sudo podman` uses separate storage, containers, networks and credentials. Rootless container UID 0 is mapped to an unprivileged host identity, not host root. Check mappings:

```bash
id
grep "^$USER:" /etc/subuid /etc/subgid
podman unshare cat /proc/self/uid_map
podman unshare cat /proc/self/gid_map
podman info --format '{{.Host.Security.Rootless}}'
```

If subordinate IDs are absent, an administrator should allocate unique, non-overlapping ranges with `usermod --add-subuids START-END --add-subgids START-END USER`; log out/in and use `podman system migrate` if required. Do not blindly reuse another user's ranges.

On native Linux, no Podman VM is normally needed. In WSL, check kernel, user namespaces, systemd and cgroups before relying on Quadlet or local Kubernetes:

```bash
ps -p 1 -o comm=
stat -fc %T /sys/fs/cgroup
uname -r
```

On Windows, Podman Desktop normally uses a Linux machine (`podman machine init`, `podman machine start`, `podman machine list`, `podman machine stop`). If Docker Desktop Kubernetes already works, you can use it independently while learning Podman on Linux. Avoid running several clusters simultaneously on a modest CPU.

## 3. Command grammar and complete help discovery

```bash
podman [GLOBAL OPTIONS] COMMAND [OPTIONS] [ARGUMENTS]
podman --help
podman run --help
podman image --help
podman image prune --help
man podman-run
man podman-build
```

Square brackets denote optional syntax, not literal characters. Global flags precede the command: `podman --log-level=debug run ...`. Common global options: `--log-level` controls verbosity; `--remote` connects to a service; `--connection NAME` chooses a saved connection; `--root PATH` changes image storage; `--runroot PATH` changes runtime state. Do not casually change storage paths.

Discover every nested command on your installed versions:

```bash
for group in image container network volume pod system secret manifest machine kube; do
  podman "$group" --help
done
```

`--help` and man pages are authoritative for exhaustive lists, defaults, aliases and platform restrictions. This handbook explains commonly used and advanced flags rather than pretending every release has the same options.

## 4. Image management

```bash
podman search nginx
podman pull docker.io/library/nginx:alpine
podman images
podman image ls
podman image inspect docker.io/library/nginx:alpine
podman history docker.io/library/nginx:alpine
podman tag docker.io/library/nginx:alpine localhost/my-nginx:1.0
podman image tree localhost/my-nginx:1.0
```

| Command | Options and meaning |
|---|---|
| search | `--limit 10` limits results; `--filter` narrows supported attributes; `--format` changes display |
| pull | `--platform linux/amd64` selects OS/architecture; `--policy always/missing/never/newer` controls pulling where supported; `--authfile FILE` selects credentials; `--tls-verify=true` verifies registry TLS |
| images | `-a` includes intermediate images; `-q` IDs only; `--no-trunc` full IDs; `--filter dangling=true` untagged candidates; `--format '{{.Repository}}:{{.Tag}}'` custom output |
| inspect | `--format '{{.Architecture}}'` selects metadata using Go templates |
| history | `--no-trunc` full layer information; `-q` IDs only |
| rmi | `-f` force removal (can affect containers); `-a` all images; avoid in shared environments |
| image prune | `-a` removes unused images, not just dangling ones; `-f` skips prompt; `--filter until=24h` age filter |

Use full registry names to avoid short-name ambiguity. Tags can change; digests identify specific content. To transfer images offline:

```bash
podman save -o nginx.tar docker.io/library/nginx:alpine
podman load -i nginx.tar
# save/load preserve image metadata; export/import concern a container filesystem.
```

`save --format oci-archive` selects OCI archive format; `load -i FILE` reads an archive. `podman export -o rootfs.tar CONTAINER` exports a filesystem; `podman import rootfs.tar localhost/recovered:1` creates an image without preserving the original build history/configuration fully.

## 5. Container lifecycle: create, run, start, stop

```bash
podman run -d --name web -p 127.0.0.1:8080:80 docker.io/library/nginx:alpine
curl http://localhost:8080
podman ps
podman stop web
podman start web
podman restart web
podman pause web
podman unpause web
podman stop web
podman rm web
```

`run` creates and starts a new container. `create` prepares one without starting it; `start` reuses an existing container. `stop` requests graceful termination before forced termination; `kill` sends a signal directly. `rm` deletes the container, not necessarily named volumes or images.

```bash
podman create --name test docker.io/library/alpine:3 sh -c 'echo hello'
podman start -a test
podman rm test
podman run --rm -it docker.io/library/alpine:3 sh
```

### Run/create options

| Flag | Explanation / example |
|---|---|
| `-d` | Detached; process continues without terminal |
| `-i`, `-t` | Keep stdin open, allocate terminal; `-it` for shell |
| `--rm` | Remove container after it exits; not for retaining stopped container diagnostics |
| `--name web` | Stable container name |
| `--replace` | Replace existing container with same name; destructive to its writable layer |
| `-p 127.0.0.1:8080:80` | Host address:host port:container port; `/udp` for UDP |
| `-P` | Publish exposed ports automatically; inspect with `podman port` |
| `--expose 80` | Declare port, does not publish it |
| `-e KEY=value` | Environment variable; `--env-file FILE` reads variables; not a secret vault |
| `-v NAME:/data` | Named volume; `/host:/container:ro,Z` bind mount with read-only/private SELinux label |
| `--mount type=bind,source=/host,target=/data,ro` | Explicit mount syntax |
| `--tmpfs /tmp:rw,noexec,nosuid,size=64m` | Temporary memory-backed storage |
| `--network NAME` | Attach to network; `none` disables network; `host` removes network isolation |
| `--network-alias db` | Additional DNS name on a suitable network |
| `--dns ADDRESS` | Custom resolver; `--add-host name:IP` static mapping |
| `--user 1000:1000` | Run process as chosen UID/GID |
| `--userns=keep-id` | Map invoking user's identity into rootless container |
| `--workdir /app` | Initial working directory |
| `--entrypoint COMMAND` | Override image entrypoint |
| `--pull=missing` | Pull only when needed; `always`, `never`, `newer` where available |
| `--cpus=1` | CPU quota equivalent to one CPU |
| `--memory=512m` | Memory limit |
| `--pids-limit=128` | Limit process count |
| `--ulimit nofile=1024:4096` | Soft/hard open-file limits |
| `--read-only` | Read-only root filesystem; explicitly mount writable paths needed by app |
| `--cap-drop=ALL` | Remove Linux capabilities; add back only necessary capabilities with `--cap-add` |
| `--security-opt=no-new-privileges` | Prevent privilege gains via exec |
| `--privileged` | Broadly disables isolation protections; avoid |
| `--device /dev/DEVICE` | Expose a specific host device; grants access subject to permissions |
| `--restart=on-failure:3` | Retry failures up to three times; use systemd for boot lifecycle |
| `--health-cmd COMMAND` | Container health probe command |
| `--health-interval=30s` | Time between checks |
| `--health-timeout=5s` | Probe timeout |
| `--health-retries=3` | Failures before unhealthy |
| `--health-start-period=20s` | Startup grace period |
| `--stop-timeout=20` | Graceful stop timeout in seconds |
| `--label app=web` | Metadata for filtering and organization |

Resource limits depend on cgroup support and delegation. A health check alone does not necessarily restart an unhealthy container.

### Lifecycle options

- `podman ps -a`: all containers, including exited; `-q`: IDs; `--filter status=exited`; `--filter name=web`; `--format '{{.Names}} {{.Status}}'`; `--pod`: pod information.
- `podman start -a NAME`: attach output; `-i`: attach stdin.
- `podman stop -t 20 NAME`: wait 20 seconds; `-a`: stop all.
- `podman restart -t 20 NAME`: restart with stop timeout.
- `podman kill --signal TERM NAME`: send TERM; default is generally KILL.
- `podman rm -f NAME`: forcibly remove running container; `-a`: all; `-v`: associated anonymous volumes (not named volumes).
- `podman wait NAME`: wait for exit and print exit code.
- `podman rename OLD NEW`: change name.

## 6. Inspect, monitor and troubleshoot containers

```bash
podman logs --tail 50 --timestamps web
podman logs -f --since 10m web
podman exec -it web sh
podman exec --user 0 web id
podman exec -w /etc web ls
podman inspect web --format '{{.State.Status}}'
podman inspect web --format '{{.State.ExitCode}}'
podman top web
podman stats --no-stream
podman port web
podman diff web
podman events --since 10m
podman cp web:/etc/nginx/nginx.conf ./nginx.conf
```

`exec -it` starts an additional process in a running container; `attach` connects to the existing main process (Ctrl-P Ctrl-Q detaches by default). `logs --follow`, `--since`, `--until`, `--tail`, `--timestamps` control output. `stats --all`, `--no-stream`, `--format` control resource reporting. `top` supports process descriptors such as `pid`, `user`, `args` (check `podman top --help`). `diff` lists added, changed, deleted paths. `inspect` is detailed JSON, pipe to `jq`.

```bash
podman inspect web | jq '.[0].State'
podman system df -v
podman info --debug
journalctl --user -n 100
ss -lntup
```

## 7. Networking

```bash
podman network create labnet
podman network ls
podman network inspect labnet
podman run -d --name web --network labnet docker.io/library/nginx:alpine
podman run --rm --network labnet docker.io/library/alpine:3 wget -qO- http://web
podman network disconnect labnet web
podman network connect labnet web
podman rm -f web
podman network rm labnet
```

Custom bridge example:

```bash
podman network create --driver bridge --subnet 10.89.20.0/24 --gateway 10.89.20.1 customnet
```

`--subnet` allocates IP space; `--gateway` sets gateway; `--ip-range` restricts allocation; `--internal` restricts external access; `--ipv6` enables IPv6; `--disable-dns` disables network DNS; `--opt` sets driver-specific options. Do not overlap your LAN/VPN. `network connect --ip ADDRESS` requests a fixed address; prefer service names. `network prune` removes unused networks.

Modern Podman commonly uses Netavark and Aardvark DNS; rootless networking may use pasta or slirp4netns depending on version. `podman info` reveals the backend. Container localhost refers to itself (or shared pod namespace), not the host. `host.containers.internal` can provide host access where configured. Publishing on `0.0.0.0` exposes a service beyond localhost; consider firewalld and authentication.

## 8. Storage, volumes and SELinux

```bash
podman volume create dbdata
podman volume ls
podman volume inspect dbdata
podman run --rm -v dbdata:/data docker.io/library/alpine:3 sh -c 'echo persistent >/data/test'
podman run --rm -v dbdata:/data:ro docker.io/library/alpine:3 cat /data/test
```

`volume create --label key=value`, `--driver local`, `--opt` driver settings; `volume ls --filter`, `-q`; `volume rm NAME`; `volume prune` removes unused volumes according to version/options. Never prune a database volume without a verified backup.

Bind mounts on SELinux-enabled distributions:

```bash
mkdir -p "$HOME/web-content"
echo hello > "$HOME/web-content/index.html"
podman run -d --name web -p 127.0.0.1:8080:80 \
  -v "$HOME/web-content:/usr/share/nginx/html:ro,Z" docker.io/library/nginx:alpine
ls -Zd "$HOME/web-content"
```

`:Z` private SELinux label, `:z` shared label, `:ro` read-only, `:rw` writable. `:U` may recursively change host ownership: use with care. Do not relabel broad system directories or disable SELinux to solve a permissions problem. `podman unshare ls -ln PATH` helps inspect mapped ownership. Default storage typically lives under `/var/lib/containers/storage` (rootful) and `~/.local/share/containers/storage` (rootless); inspect rather than assume.

Backup a stopped or application-consistent volume (for databases prefer native backup tools):

```bash
podman volume export dbdata --output dbdata.tar
podman volume create restored
podman volume import restored dbdata.tar
```

## 9. Build images: Containerfile/Dockerfile

```bash
mkdir -p ~/container-lab/site && cd ~/container-lab/site
printf '<h1>My Linux DevOps lab</h1>\n' > index.html
cat > Containerfile <<'EOT'
FROM docker.io/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOT
podman build -t localhost/lab-site:1.0 .
podman run -d --name lab-site -p 127.0.0.1:8082:80 localhost/lab-site:1.0
curl http://localhost:8082
```

`FROM` base image; `RUN` build-time shell command; `COPY` copy context files; `ADD` additional archive/URL behavior; `WORKDIR` working directory; `ENV` runtime/build environment default; `ARG` build argument; `USER` runtime identity; `EXPOSE` metadata; `ENTRYPOINT` executable; `CMD` default arguments/command; `HEALTHCHECK` health probe; `LABEL` metadata; `VOLUME` declared mount location. Prefer exec-form JSON for signal handling. Build context `.` determines accessible files; use `.containerignore` or `.dockerignore` to exclude `.git`, `.env`, credentials and local virtualenvs.

| Build option | Meaning |
|---|---|
| `-t name:tag` | Name resulting image; repeat for multiple tags |
| `-f PATH` | Select Containerfile |
| `--no-cache` | Rebuild without cache |
| `--layers` | Enable intermediate layer caching |
| `--pull=always` | Refresh base image |
| `--build-arg KEY=value` | Pass build argument; not safe for secrets |
| `--target stage` | Build named multi-stage target |
| `--platform linux/amd64` | Target architecture; cross-building may need emulation |
| `--secret id=token,src=FILE` | Build-time secret mount; use compatible `RUN --mount=type=secret,id=token` |
| `--label key=value` | Add metadata |
| `--format oci` | OCI image format; Docker format also available |
| `--iidfile FILE` | Write image ID to file |
| `--network none` | Disable networking for build RUN steps |

### Django image example

Assume `requirements.txt` contains Django and Gunicorn, and `config/wsgi.py` exists. Adapt project name. Do not bake `.env` or private keys into the image.

```dockerfile
FROM docker.io/library/python:3.14-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && useradd -m -u 10001 app
COPY --chown=10001:10001 . .
USER 10001
EXPOSE 8000
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

```bash
podman build -t localhost/django-api:1.0 .
podman run --name api -d -p 127.0.0.1:8000:8000 --env-file .env localhost/django-api:1.0
podman logs api
```

Configure ALLOWED_HOSTS, database, static files, migrations and secrets in the actual project. Use `uv export --format requirements-txt --no-dev` if your uv project needs an exported requirements file (check its lock and workspace dependencies). Production builds should pin verified dependency and image versions/digests.

## 10. Registry workflows

```bash
podman login docker.io
podman tag localhost/lab-site:1.0 docker.io/YOUR_ACCOUNT/lab-site:1.0
podman push docker.io/YOUR_ACCOUNT/lab-site:1.0
podman logout docker.io
```

Replace account and use a token where supported. `login --username NAME --password-stdin` accepts password via stdin; avoid `-p PASSWORD` in shell history. `--authfile FILE` custom credentials file. `push --digestfile FILE` records pushed digest; `--tls-verify` controls certificate validation; use trusted CAs instead of disabling it. For multi-architecture builds explore `podman manifest create/add/inspect/push --all` and appropriate native builders or emulation.

## 11. Pods and multi-container applications

```bash
podman pod create --name demo -p 127.0.0.1:8083:80
podman run -d --pod demo --name pod-web docker.io/library/nginx:alpine
podman run --rm --pod demo docker.io/library/alpine:3 wget -qO- http://localhost
podman pod ps
podman pod inspect demo
podman pod top demo
podman pod stop demo
podman pod start demo
podman pod rm -f demo
```

Publish ports when creating the pod. Containers share network namespace, so localhost works between them and they cannot bind the same port. `pod create --network NAME`, `--share` selects namespaces, `--label`, `--infra` manages infra container; `pod ps --ctr-names`, `--ctr-status`, `--filter`; `pod stop/start/restart -a`; `pod rm -f` force deletes. A Podman pod is not managed by a Kubernetes control plane.

### Compose example: PostgreSQL + Django

Save as `compose.yaml` in your Django project. Configure Django to read DATABASE_URL (e.g. via a suitable library) and install a PostgreSQL driver. The sample password is for local testing only; replace with a secret in real deployments.

```yaml
services:
  db:
    image: docker.io/library/postgres:17
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: lab-only-change-me
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: [CMD-SHELL, 'pg_isready -U appuser -d appdb']
      interval: 10s
      timeout: 5s
      retries: 5
  api:
    build: .
    environment:
      DATABASE_URL: postgresql://appuser:lab-only-change-me@db:5432/appdb
    ports:
      - '127.0.0.1:8000:8000'
    depends_on:
      - db
volumes:
  pgdata:
```

```bash
podman compose version
podman compose up -d --build
podman compose ps
podman compose logs -f api
podman compose exec api python manage.py migrate
podman compose down
```

`podman compose` delegates to an external provider such as `podman-compose` or Docker Compose. Install an available provider and check its version/help. `up -d` detached, `--build` rebuild, `--force-recreate` recreate; `-f FILE` chooses compose file (before subcommand); `-p PROJECT` project name; `logs --tail 50`; `exec -T` disables TTY; `run --rm SERVICE COMMAND` one-off task; `down -v` deletes project volumes, potentially destroying database data. `depends_on` in this short example orders startup, not readiness; retry DB connections or use supported health conditions.

## 12. Podman secrets and configuration

```bash
read -rs -p 'Secret: ' DB_PASSWORD; echo
printf '%s' "$DB_PASSWORD" | podman secret create db-password -
unset DB_PASSWORD
podman secret ls
podman secret inspect db-password
podman run --rm --secret db-password docker.io/library/alpine:3 ls -l /run/secrets
podman secret rm db-password
```

Secret defaults to file mount; `--secret NAME,type=env,target=VAR` injects environment variable (greater exposure risk). `secret create --driver` chooses storage driver; `--replace` replaces existing secret when supported. Recreate containers to ensure updated values. Secret storage is not automatically an encrypted external vault.

| Path | Role |
|---|---|
| `/etc/containers/containers.conf` | System defaults: runtime, logging, networking, engine |
| `~/.config/containers/containers.conf` | User overrides |
| `/etc/containers/registries.conf` and `.d/` | Registry search, mirrors, policy on endpoints |
| `/etc/containers/storage.conf` | Storage driver, graphroot and runroot |
| `~/.config/containers/storage.conf` | User storage configuration |
| `/etc/containers/policy.json` | Image trust policy |
| `/etc/containers/certs.d/REGISTRY/` | Registry certificate configuration |
| `/etc/subuid`, `/etc/subgid` | Subordinate ID ranges |

Check `man containers.conf`, `man containers-registries.conf`, `man containers-storage.conf`. Defaults and precedence are distro-specific. Avoid changing main vendor files when supported drop-in files can override them.

## 13. systemd, Quadlet and automatic startup

For Podman versions supporting Quadlet, save `~/.config/containers/systemd/lab-web.container`:

```ini
[Unit]
Description=Rootless lab nginx
[Container]
Image=docker.io/library/nginx:alpine
ContainerName=quadlet-web
PublishPort=127.0.0.1:8084:80
[Service]
Restart=on-failure
TimeoutStartSec=180
[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user start lab-web.service
systemctl --user status lab-web.service
journalctl --user -u lab-web.service -f
sudo loginctl enable-linger "$USER"
```

`[Install]` sets boot integration through generated units; do not rely on enabling the generated unit directly. Rootful Quadlets generally live in `/etc/containers/systemd/` and use system-wide `systemctl`. Quadlet supports `.container`, `.pod`, `.volume`, `.network`, `.kube` and other types depending on version. `Volume=`, `EnvironmentFile=`, `Network=`, `HealthCmd=`, `AutoUpdate=registry` are useful keys; see `man podman-systemd.unit`. For registry auto-update, inspect `podman auto-update --dry-run` and understand the `podman-auto-update.timer` before enabling unattended upgrades. A fixed digest does not advance automatically like a mutable tag.

## 14. Buildah and Skopeo

### Buildah

```bash
# Capture the working container name:
c=$(buildah from docker.io/library/alpine:3)
buildah run "$c" -- apk add --no-cache curl
buildah config --cmd '["curl","--version"]' "$c"
buildah commit "$c" localhost/curl-lab:1
buildah rm "$c"
podman run --rm localhost/curl-lab:1
```

`buildah bud -t IMAGE -f Containerfile .` builds from file; `from --name` names working container; `run --` separates commands; `copy CONTAINER SRC DEST` copies files; `config --env`, `--user`, `--workingdir`, `--entrypoint`, `--cmd` set metadata; `commit --format oci` creates image; `containers`, `images`, `inspect`, `rm`, `rmi` manage state. Rootless filesystem mounting may need `buildah unshare`. Use Containerfiles for reproducibility rather than ad hoc changes.

### Skopeo

```bash
skopeo inspect docker://docker.io/library/nginx:alpine
skopeo inspect --raw docker://docker.io/library/nginx:alpine
skopeo copy docker://docker.io/library/nginx:alpine oci:./nginx-oci:alpine
```

`inspect --config` retrieves config; `--raw` raw manifest; `--override-arch amd64` chooses architecture. `copy --all` transfers all manifest-list variants; `--src-authfile`, `--dest-authfile` select credentials; `--src-tls-verify`, `--dest-tls-verify` TLS controls (keep verification enabled). Transports include `docker://`, `oci:`, `docker-archive:`, `containers-storage:`. `skopeo sync` mirrors groups of images; `delete` deletes a remote image when registry permits it (destructive). Use help for precise transport grammar.

## 15. Cleanup and system tools

```bash
podman system df -v
podman container prune
podman image prune
podman network prune
podman system prune
```

`system prune -a` extends image cleanup; `--volumes` includes volumes; `-f` skips confirmation. `podman system reset` deletes Podman storage and state; never run as routine troubleshooting. `podman system migrate` handles selected runtime/version migrations. `podman system service --time=0` runs the API service; prefer `systemctl --user enable --now podman.socket` for compatible local clients. Socket access grants control over containers under that account; never expose it unauthenticated over TCP.

## 16. Kubernetes: architecture and installation choices

Control plane: API server, etcd, scheduler, controller manager. Worker: kubelet, CRI runtime, network components; Pods run application containers. CNI provides networking; CSI provides storage integration. A Deployment manages ReplicaSets and Pods; Service gives stable network identity; Ingress/Gateway routes external HTTP traffic when matching controller is installed.

| Choice | When to use | Tradeoff |
|---|---|---|
| Docker Desktop Kubernetes | Continue existing Windows lab | Separate from Linux Podman storage |
| kind | Disposable clusters, CI | Runs nodes as containers; Podman provider is experimental and needs rootless prerequisites |
| minikube | Interactive development | Driver and runtime choices; Podman driver experimental |
| K3s | Lightweight dedicated Linux server/VM | Bundled components; changes host networking |
| kubeadm | Learn full cluster administration | Requires runtime, CNI, node setup |
| OpenShift Local | Red Hat/OpenShift-specific learning | Heavy for small computers |
| k3d | K3s nodes in Docker containers | Docker-compatible engine; not a guaranteed Podman substitute |

For a two-core laptop, start a single-node kind or use the existing Docker Desktop cluster, not all simultaneously. For a dedicated Linux home lab, K3s is a practical next step; kubeadm teaches more manual setup.

### Install kubectl on Linux (x86_64)

Check cluster version first; kubectl should be within one minor version of API server. For a new cluster, the following fetches the published stable client; use matching release if needed. ARM64 users change architecture.

```bash
VER=$(curl -fsSL https://dl.k8s.io/release/stable.txt)
curl -fLO "https://dl.k8s.io/release/${VER}/bin/linux/amd64/kubectl"
curl -fLO "https://dl.k8s.io/release/${VER}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
# Only install if verification reports OK:
sudo install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
source <(kubectl completion bash)
```

For package-managed installation use the official `pkgs.k8s.io` repository for the chosen minor version (see official link at end), rather than outdated yum/apt repositories. `kubectl` alone does not create a cluster.

### kind with Podman (local experiment)

Install kind from its official release page, select Linux architecture, verify published checksum and install as `/usr/local/bin/kind`. On rootless Linux use cgroup v2 and systemd delegation; consult kind rootless guide for distribution-specific requirements.

```bash
export KIND_EXPERIMENTAL_PROVIDER=podman
kind create cluster --name lab --wait 5m
kubectl cluster-info --context kind-lab
kubectl get nodes -o wide
kind get clusters
kind export logs ./kind-logs --name lab
# Cleanup only when finished:
kind delete cluster --name lab
```

`create cluster --config FILE` sets node topology/port mappings; `--image` selects node image; `--name`, `--wait`, `--retain` keeps failed nodes for investigation. `kind load docker-image` imports local engine images (provider compatibility varies); registry push or `kind load image-archive FILE --name lab` is another route. For rootless Podman issues, consult https://kind.sigs.k8s.io/docs/user/rootless/; do not disable host security blindly.

### minikube

Install the signed/verified release using https://minikube.sigs.k8s.io/docs/start/. Choose one supported driver; the Podman driver is experimental.

```bash
minikube start --driver=podman --container-runtime=cri-o --cpus=2 --memory=3072
minikube status
minikube kubectl -- get nodes
minikube addons list
minikube addons enable metrics-server
minikube image load localhost/lab-site:1.0
minikube service web --url
minikube stop
minikube delete
```

Rootless Podman driver may require `minikube config set rootless true` and containerd instead of CRI-O; follow driver documentation. `start -p NAME` profile; `--nodes N`, `--kubernetes-version VERSION`, `--driver`, `--container-runtime`; `ssh` node shell, `logs` diagnostics, `dashboard` UI, `tunnel` provides LoadBalancer routing in supported setups. `delete --all --purge` removes all profiles/configuration: destructive.

### K3s on a dedicated Linux machine

Read installer and requirements before running. Use official release verification and a supported OS. Example installer workflow:

```bash
curl -fsSLo install-k3s.sh https://get.k3s.io
less install-k3s.sh
# After reviewing and trusting the installer:
sh install-k3s.sh
sudo systemctl status k3s
sudo k3s kubectl get nodes
mkdir -p ~/.kube
sudo install -m 0600 -o "$USER" /etc/rancher/k3s/k3s.yaml ~/.kube/k3s-lab.yaml
export KUBECONFIG="$HOME/.kube/k3s-lab.yaml"
kubectl get nodes
```

Protect kubeconfig as an administrative credential. K3s bundles containerd and commonly includes Traefik and local-path storage; options vary by release. Worker join uses server URL and node token; protect token and do not publish it. `INSTALL_K3S_EXEC` passes server/agent flags; `--disable traefik` omits bundled ingress; `--node-ip` sets node address. See https://docs.k3s.io/installation for system/network requirements, firewall rules and upgrade procedure. Uninstall script removes local cluster state; do not use casually.

### kubeadm: full administration path

Install compatible containerd or CRI-O, kubelet, kubeadm and kubectl using official OS instructions; enable runtime and kubelet. Configure cgroup driver consistently (systemd recommended on systemd hosts), CRI socket, swap policy, network forwarding, firewall and unique node identities. Use supported CNI and align pod CIDR with it. Do not treat the following as a complete installation script:

```bash
sudo kubeadm init --pod-network-cidr=YOUR_CNI_CIDR
# After successful initialization, as normal user:
mkdir -p ~/.kube
sudo install -m 0600 -o "$USER" /etc/kubernetes/admin.conf ~/.kube/config
# Install chosen CNI using its official instructions before expecting Ready nodes.
kubectl get nodes
sudo kubeadm token create --print-join-command
```

`kubeadm init --config FILE`, `--apiserver-advertise-address`, `--control-plane-endpoint`, `--cri-socket`, `--kubernetes-version`; `join --token`, `--discovery-token-ca-cert-hash`, `--control-plane`; `upgrade plan/apply/node`; `certs check-expiration`; `reset` destructively removes node cluster configuration and may leave network rules. Do not expose join tokens. A single-node kubeadm lab may require intentionally removing control-plane scheduling taint (not recommended for production): `kubectl taint nodes --all node-role.kubernetes.io/control-plane-`.

## 17. kubectl command structure and contexts

```bash
kubectl [GLOBAL OPTIONS] COMMAND [TYPE] [NAME] [OPTIONS]
kubectl --help
kubectl get --help
kubectl create deployment --help
kubectl rollout restart --help
kubectl api-resources -o wide
kubectl api-versions
kubectl explain deployment.spec.template.spec.containers --recursive
```

Global options: `--context NAME` chooses cluster/user/namespace combination; `--kubeconfig FILE` chooses config; `-n NAMESPACE` chooses namespace; `--request-timeout=30s` limits request; `-v=6` increases client logs (may reveal sensitive operational information); `--as USER` impersonates only when authorized. Avoid `--insecure-skip-tls-verify`.

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context kind-lab
kubectl config view
kubectl config set-context --current --namespace=dev
kubectl config get-clusters
kubectl config get-users
kubectl cluster-info
kubectl auth can-i get pods -n dev
```

Always confirm current context before destructive commands. Default kubeconfig is `~/.kube/config`; Linux uses colon-separated `KUBECONFIG` paths, Windows uses semicolon. `config view --minify` shows current context config; `--raw` can expose secrets, so do not share its output.

## 18. Kubernetes resources and operations

| Resource | Purpose | Short name |
|---|---|---|
| Pod | One or more containers | po |
| Deployment | Stateless replicated applications | deploy |
| ReplicaSet | Maintains replica count | rs |
| StatefulSet | Stable identities/storage | sts |
| DaemonSet | Pod per eligible node | ds |
| Job | Run task to completion | job |
| CronJob | Schedule Jobs | cj |
| Service | Stable network endpoint | svc |
| ConfigMap | Non-secret configuration | cm |
| Secret | Sensitive configuration | secret |
| PersistentVolume | Storage resource | pv |
| PersistentVolumeClaim | Storage request | pvc |
| StorageClass | Dynamic provisioning policy | sc |
| Namespace | Logical partition | ns |
| Ingress | HTTP routing rules | ing |
| NetworkPolicy | Pod traffic rules | netpol |
| HorizontalPodAutoscaler | Scaling rules | hpa |

### get / describe / explain

```bash
kubectl get pods -A -o wide
kubectl get pods -n dev -l app=web
kubectl get pods --field-selector=status.phase=Running
kubectl get pods -w
kubectl get pod NAME -o yaml
kubectl get pods -o json | jq '.items[].metadata.name'
kubectl get pods -o custom-columns=NAME:.metadata.name,IP:.status.podIP
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl describe pod NAME
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

`-A` all namespaces; `-o wide/yaml/json/name/jsonpath/custom-columns`; `-l` label selector; `--field-selector` supported server-side fields; `-w` watch; `--sort-by` sort; `--show-labels` show labels; `--no-headers` omit heading. `describe` presents human-readable details and recent related events. `get all` does NOT return all resource types.

### create / apply / edit / patch / delete

```bash
kubectl create namespace dev
kubectl create deployment web --image=nginx:alpine --replicas=2 -n dev
kubectl create deployment example --image=nginx:alpine --dry-run=client -o yaml
kubectl apply -f app.yaml
kubectl apply -f ./manifests/ -R
kubectl diff -f app.yaml
kubectl apply --dry-run=server -f app.yaml
kubectl edit deployment web -n dev
kubectl patch deployment web -n dev --type=merge -p '{"spec":{"replicas":3}}'
kubectl delete -f app.yaml
```

`create` makes new objects; `apply` creates/updates declarative objects; `edit` changes live resources (record changes in Git); `patch --type=merge/json/strategic` uses different patch formats; strategic merge is not supported for many CRDs. `-f` file or URL (review remote manifests first), `-R` recursive, `-k DIR` Kustomize, `--server-side` API server field management, `--field-manager NAME` field ownership, `--dry-run=client/server` preview, `-o yaml` output. `diff` returns 1 when differences exist, not necessarily failure. Delete options: `--wait`, `--timeout=60s`, `--grace-period=30`, `--cascade=foreground/background/orphan`, `--ignore-not-found`; `--force --grace-period=0` can break workload guarantees. Avoid `--all` without checking scope.

### logs / exec / debugging

```bash
kubectl logs -n dev deployment/web --tail=50
kubectl logs -n dev POD -c CONTAINER --previous
kubectl logs -n dev -l app=web --all-containers=true --prefix
kubectl exec -it -n dev POD -c CONTAINER -- sh
kubectl cp -n dev POD:/tmp/file ./file -c CONTAINER
kubectl port-forward -n dev service/web 8080:80
kubectl top nodes
kubectl top pods -A --containers
```

`logs -f` follow; `--since=10m`; `--timestamps`; `--previous` previous terminated instance; `-c` container; `--all-containers`; `--prefix` annotate lines. `exec --` separates kubectl arguments from container command. `cp` generally requires tar inside container. `port-forward --address 127.0.0.1` is local by default; avoid binding publicly. `top` requires Metrics API (often metrics-server). `kubectl debug POD -it --image=busybox:1.36 --target=CONTAINER` can add an ephemeral debugging container if allowed by RBAC/admission/runtime; do not assume application images contain a shell.

### rollout / scaling / labels

```bash
kubectl scale deployment/web --replicas=3 -n dev
kubectl set image deployment/web nginx=nginx:alpine -n dev
kubectl rollout status deployment/web -n dev --timeout=120s
kubectl rollout history deployment/web -n dev
kubectl rollout undo deployment/web -n dev
kubectl rollout restart deployment/web -n dev
kubectl label pod POD tier=frontend --overwrite -n dev
kubectl annotate deployment web owner=platform --overwrite -n dev
kubectl wait --for=condition=available deployment/web -n dev --timeout=120s
```

`rollout undo --to-revision=N` rolls back pod template, not database changes; `pause/resume` manage deployment rollouts; `history --revision=N` shows a revision. `scale --current-replicas=N` protects against unexpected replica count. `label KEY-` removes label; `annotate KEY-` removes annotation. Do not change labels used by selectors without understanding consequences.

## 19. Complete Kubernetes web application lab

Save as `web.yaml` and use any working cluster. It uses a public image, so no custom-image transfer required.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: docker.io/library/nginx:alpine
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 250m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: dev
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
  type: ClusterIP
```

```bash
kubectl apply -f web.yaml
kubectl get deploy,po,svc -n dev
kubectl rollout status deployment/web -n dev
kubectl get endpointslices -n dev -l kubernetes.io/service-name=web
kubectl port-forward -n dev svc/web 8080:80
# In another terminal:
curl http://127.0.0.1:8080
```

`requests` guide scheduling, `limits` constrain runtime; `50m` = 0.05 CPU, `Mi` = binary mebibytes. Readiness removes unready endpoints from Service routing; liveness restarts failing containers; startup probes protect slow-starting apps. Selector labels must match pod labels. `containerPort` documents a port, not a host binding.

### Service networking

- ClusterIP: internal virtual address. DNS `web.dev.svc.cluster.local` if default domain; same namespace usually just `web`.
- NodePort: exposes port on nodes (typically 30000–32767); access depends on VM/network/firewall.
- LoadBalancer: requires a load-balancer integration, not automatic on every local/bare-metal cluster. Docker Desktop or minikube may provide host routing differently.
- ExternalName: DNS alias to external name, no proxying.

```bash
kubectl expose deployment web -n dev --name=web-node --type=NodePort --port=80 --target-port=80
kubectl get svc -n dev
kubectl run dns-test -n dev --rm -it --restart=Never --image=busybox:1.36 -- nslookup web
```

Ingress requires an installed controller; creating Ingress alone does nothing. Choose an actively supported Gateway API or Ingress implementation and its matching class. Example Ingress rule (replace class with actual installed class):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: dev
spec:
  ingressClassName: YOUR_CONTROLLER_CLASS
  rules:
    - host: web.lab.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Set local DNS or hosts mapping to the controller's reachable IP. TLS requires a certificate secret and controller configuration. Do not assume a NodePort can be accessed directly from Windows when nodes run inside a VM.

## 20. From Podman image to Kubernetes

Kubernetes nodes have their own image storage. Building an image with Podman does not make it visible to a cluster automatically.

```bash
podman build -t localhost/lab-site:1.0 .
podman save --format docker-archive -o lab-site.tar localhost/lab-site:1.0
kind load image-archive lab-site.tar --name lab
# For kind lab only; use registry workflow for portable clusters:
kubectl set image deployment/web nginx=localhost/lab-site:1.0 -n dev
kubectl rollout status deployment/web -n dev
```

For a non-latest tag Kubernetes commonly defaults to IfNotPresent on initial creation; explicitly set `imagePullPolicy: IfNotPresent` for imported local images or `Never` for strict offline labs. For other clusters, push a fully qualified image to a registry accessible to nodes and update the manifest. For private registries configure `imagePullSecrets` and trusted TLS. Do not share registry credentials in YAML or Git. `podman kube generate NAME` exports Kubernetes-style YAML from a local container/pod; `podman kube play FILE` runs supported Kubernetes YAML locally; `podman kube down FILE` stops/removes corresponding workloads. `kube play --replace`, `--network`, `--build` are version-dependent options. Generated manifests need review: host paths, image references, Pod versus Deployment and service/network semantics differ. Podman does not implement the entire Kubernetes API.

## 21. Configuration, database and persistent storage

```bash
kubectl create configmap app-config -n dev --from-literal=DEBUG=False
kubectl create configmap file-config -n dev --from-file=settings.ini
# A local file named password.txt should be permission-restricted and excluded from Git:
kubectl create secret generic db-secret -n dev --from-file=POSTGRES_PASSWORD=./password.txt
kubectl get configmap,secret -n dev
kubectl get storageclass,pv
kubectl get pvc -n dev
```

ConfigMap is nonsecret; Secret values are base64 encoded in API serialization, not automatically encrypted at rest. Enable appropriate encryption/RBAC and external secret management for production. `--from-env-file`, `--from-file`, `--from-literal` create entries; avoid sensitive literals in command history. The following is a single-replica database lab assuming a default dynamic StorageClass and the secret above:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata
  namespace: dev
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 2Gi
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: dev
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: dev
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: docker.io/library/postgres:17
          env:
            - name: POSTGRES_DB
              value: appdb
            - name: POSTGRES_USER
              value: appuser
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: POSTGRES_PASSWORD
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: [pg_isready, -U, appuser, -d, appdb]
            periodSeconds: 5
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: pgdata
```

Save as `postgres.yaml`, apply with `kubectl apply -f postgres.yaml`, inspect PVC and pods. Django Deployment should use `DB_HOST=postgres`, `DB_PORT=5432`, `DB_NAME=appdb`, `DB_USER=appuser` and `DB_PASSWORD` from `secretKeyRef`, then configure Django settings to read them. Use a Job for controlled migrations. For production prefer managed databases or an appropriate database operator/StatefulSet, backups and tested recovery. A local PVC is not a backup and deleting a claim may delete underlying data depending on reclaim policy.

## 22. Kubernetes productivity tools

Install only tools you need. Download verified binaries/releases for your architecture from the links below; distro repositories may offer older packages. Keep tools compatible with your cluster.

### Helm: package manager

A chart is a package of templated Kubernetes manifests. A release is one installed instance. A values file configures templates.

```bash
helm version
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami --versions
helm create mychart
helm lint ./mychart
helm template myapp ./mychart -n dev -f values.yaml
helm upgrade --install myapp ./mychart -n dev --create-namespace --wait --timeout 5m
helm list -A
helm status myapp -n dev
helm get values myapp -n dev
helm history myapp -n dev
helm rollback myapp 1 -n dev --wait
helm uninstall myapp -n dev
```

For the commands above create a `values.yaml` or omit `-f values.yaml` to use chart defaults. The Bitnami repo demonstrates discovery; individual chart/image availability and licensing may change. `--version` pins chart version; `-f` values overrides (repeatable); `--set KEY=VALUE` inline override, avoid secrets; `--dry-run` preview (may expose rendered secrets); `--wait`, `--timeout` control readiness; `--create-namespace`; `helm show values CHART` inspect supported fields; `helm dependency update` resolves dependencies; `helm package` archives charts; `helm pull --untar` downloads/extracts. Helm rollback does not necessarily revert data or CRDs. For OCI charts use `oci://REGISTRY/PATH` with appropriate registry login.

### Kustomize: environment overlays

```text
app/
  base/
    deployment.yaml
    service.yaml
    kustomization.yaml
  overlays/dev/
    kustomization.yaml
```

Base kustomization references files through `resources: [deployment.yaml, service.yaml]`. Dev overlay references `resources: [../../base]` and can set `namespace: dev`, `namePrefix: dev-`, `images` overrides, `replicas`, and `patches` (check matching resource names). Every kustomization uses `apiVersion: kustomize.config.k8s.io/v1beta1` and `kind: Kustomization`.

```bash
kubectl kustomize app/overlays/dev
kubectl diff -k app/overlays/dev
kubectl apply -k app/overlays/dev
```

Built into kubectl; standalone `kustomize build DIR` is optional. Use for Git-tracked environment differences without maintaining copies of every YAML file.

### K9s: interactive terminal dashboard

Install from https://k9scli.io/topics/install/. Launch `k9s -n dev` or `k9s --context kind-lab`; `k9s --readonly` prevents many write actions. `:pods`, `:svc`, `:deploy`, `:ns` navigate views; `/` filters, `Enter` drills down, `Esc` goes back, `?` displays current shortcuts, `l` logs, `d` describe, `s` shell where supported. Use help for version-specific keys and beware delete/edit shortcuts. `Ctrl-C` exits.

### kubectx and kubens

Install from https://github.com/ahmetb/kubectx (or distro packages). `kubectx` lists contexts, `kubectx kind-lab` switches, `kubectx -` switches back; `kubens` lists namespaces, `kubens dev` switches, `kubens -` switches back. Optional fzf gives interactive selection. Equivalent native commands: `kubectl config use-context`, `kubectl config set-context --current --namespace=dev`.

### stern: multi-pod logs

Install from https://github.com/stern/stern. `stern web -n dev` follows matching pods, `stern . -n dev --selector app=web --since 10m` filters labels and time, `--container REGEX` limits containers, `--exclude REGEX` hides matching lines, `--tail 100` limits historical logs. Use `stern --help`. Useful when pods restart or scale and individual `kubectl logs` commands become tedious.

### krew: kubectl plugin manager

Install following https://krew.sigs.k8s.io/docs/user-guide/setup/install/. Ensure `~/.krew/bin` (or custom KREW_ROOT/bin) is on PATH. `kubectl krew update`, `kubectl krew search`, `kubectl krew info NAME`, `kubectl krew install NAME`, `kubectl krew list`, `kubectl krew upgrade`, `kubectl krew uninstall NAME`. Plugins execute local code with your kubeconfig access; inspect trust and permissions.

### Other useful tools

| Tool | Typical usage |
|---|---|
| Headlamp | GUI, browse resources, inspect logs; use least-privilege kubeconfig |
| Podman Desktop | Build images, inspect containers and pods; extensions for local clusters |
| Cockpit + cockpit-podman | Linux server GUI; restrict access to management interface |
| crictl | `sudo crictl ps -a`, `crictl pods`, `crictl logs ID`, `crictl inspect ID`, `crictl images`; configure CRI endpoint in `/etc/crictl.yaml` on nodes |
| nerdctl | Docker-like containerd CLI; `nerdctl --namespace k8s.io images` on a suitable node; avoid modifying kubelet-managed containers |
| Trivy | `trivy image IMAGE`, `trivy fs .`, `trivy config .`, `trivy image --severity HIGH,CRITICAL IMAGE`; scan before deployment |
| Cosign | `cosign sign IMAGE@sha256:DIGEST`, `cosign verify --certificate-identity ID --certificate-oidc-issuer ISSUER IMAGE@sha256:DIGEST`; use trusted identity/signing policy |
| kubeconform | `kubeconform -strict -summary ./manifests`; schema validation, configure CRD schemas separately |
| jq / yq | `kubectl get pods -o json \| jq '.items[].metadata.name'`; Mike Farah yq: `yq '.spec.replicas' deployment.yaml` (other yq implementations differ) |
| Argo CD / Flux | GitOps reconciliation from reviewed Git manifests; install after mastering Kubernetes basics |
| Prometheus / Grafana | Metrics collection and dashboards; use resource-conscious installation |
| Ansible | Automate host provisioning; `ansible all -i inventory -m ping`, `ansible-playbook -i inventory setup.yml --check` (check mode not universal) |

## 23. Security and troubleshooting playbook

### Container security checklist

Run rootless where possible; use trusted pinned images; do not mount the engine socket inside arbitrary workloads; drop capabilities; use nonroot application users; keep SELinux enforcing; configure seccomp defaults; limit resources; protect secrets; scan images; back up volumes; patch host/kernel/runtime; bind lab services to loopback. A container is not equivalent to a full VM security boundary.

### Kubernetes security example

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: [ALL]
  seccompProfile:
    type: RuntimeDefault
```

This is a container-level snippet, not a standalone resource. Use only with an image designed to run with this UID, writable volumes for required paths, and unprivileged listening port. The stock nginx example earlier may need modifications. Use namespace Pod Security Admission policies, least-privilege RBAC, network policies enforced by a supporting CNI, secure API access, secret protection and audit logs. NetworkPolicy is not enforced by every CNI. Restrict ServiceAccount token mounting where unnecessary.

### Diagnose by symptom

| Symptom | Investigate | Likely resolution |
|---|---|---|
| Container exits | `podman ps -a`, `podman logs NAME`, `podman inspect NAME` | Fix entrypoint, missing env, permissions or process crash |
| Port already used | `ss -lntp`, `podman port NAME` | Choose unused host port; do not kill unknown process |
| Rootless bind denied | `id`, `ls -ln`, `ls -Z`, `podman unshare ls -ln PATH` | Fix UID mapping/permissions/SELinux label |
| SELinux refusal | `sudo ausearch -m AVC -ts recent`, `ls -Z` | Correct label or narrowly scoped policy; do not disable SELinux |
| Registry error | `podman pull IMAGE`, `skopeo inspect docker://IMAGE` | Check name, credentials, DNS, certificates, architecture |
| Disk full | `df -h`, `df -i`, `podman system df -v` | Carefully remove unused resources; expand storage or rotate logs |
| Pod Pending | `kubectl describe pod`, `kubectl get nodes,pvc` | Insufficient resources, taints or unbound PVC |
| ImagePullBackOff | `kubectl describe pod` | Registry auth/name/tag/TLS, node image storage |
| CrashLoopBackOff | `kubectl logs POD --previous`, describe | Fix app or probes, check exit code and OOM |
| Service unreachable | `kubectl get svc,endpointslices`, describe, port-forward | Correct selectors, readiness, port, network or firewall |
| Node NotReady | `kubectl describe node`, `journalctl -u kubelet`, `crictl info` | Fix runtime, CNI, disk or node configuration |
| Forbidden | `kubectl auth can-i VERB RESOURCE -n NS` | Request required RBAC, avoid blanket admin grants |
| DNS failure | `kubectl get pods -n kube-system`, test nslookup | Investigate CoreDNS, CNI and network policies |
| PVC Pending | `kubectl describe pvc`, `kubectl get sc` | Install/configure storage provisioner or correct StorageClass |

Use `journalctl -u containerd -b`, `journalctl -u crio -b`, `journalctl -u k3s -b` only for the runtime/service actually installed. On systemd Linux `systemctl status SERVICE`, `journalctl -u SERVICE --since '20 minutes ago'`, `systemctl cat SERVICE` are central troubleshooting commands. For host networking inspect `ip a`, `ip r`, `ss -lntup`, `firewall-cmd --list-all` (if firewalld is active); do not flush firewall rules to test a problem.

## 24. DevOps workflow and learning roadmap

1. Write application and automated tests (Django/DRF, FastAPI, React).
2. Write Containerfile and ignore files; build with Podman; run and test locally.
3. Compose API, database, Redis and reverse proxy as separate services; persist data and use secrets.
4. Scan image, tag with a version or commit SHA, push to registry. CI (GitHub Actions, GitLab CI, Jenkins) can automate these steps; use scoped credentials.
5. Define Kubernetes Deployment, Service, ConfigMap, Secrets, probes, resource limits and storage.
6. Apply to local cluster, test network access, scale, roll out, and roll back.
7. Use Helm/Kustomize for environment-specific deployments; monitor with K9s and stern.
8. Add TLS, network policies, RBAC, metrics, backups, and GitOps. Treat production upgrades as planned operations.

For your React + Django architecture, build a separate frontend and backend image, place PostgreSQL/MariaDB on private networking, and route requests through a reverse proxy or Kubernetes Gateway/Ingress controller. Object storage such as S3 can keep media outside ephemeral containers. Keep database migration/backup procedures separate from frontend updates. On an older CPU check image requirements (e.g. database CPU instruction requirements) before deploying.

### Official documentation and installation sources

- Podman commands and manuals: https://docs.podman.io/en/stable/Commands.html
- Podman run: https://docs.podman.io/en/latest/markdown/podman-run.1.html
- Podman build: https://docs.podman.io/en/stable/markdown/podman-build.1.html
- Quadlet: https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html
- Red Hat container tools: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/building_running_and_managing_containers/index
- Buildah: https://buildah.io/ ; Skopeo: https://github.com/containers/skopeo
- Podman Desktop: https://podman-desktop.io/
- Kubernetes installation tools: https://kubernetes.io/docs/tasks/tools/
- kubectl reference: https://kubernetes.io/docs/reference/kubectl/
- kubectl Linux installation: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
- kubeadm installation: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- kind: https://kind.sigs.k8s.io/docs/user/quick-start/
- minikube Podman driver: https://minikube.sigs.k8s.io/docs/drivers/podman/
- K3s: https://docs.k3s.io/
- Helm: https://helm.sh/docs/
- K9s: https://k9scli.io/
- Trivy: https://trivy.dev/
- Cosign: https://docs.sigstore.dev/
- Kubernetes security: https://kubernetes.io/docs/concepts/security/

**Scope and validation:** This is a practical reference, not a verbatim listing of every flag across all versions. Commands and YAML were authored as examples; they were not executed against your Linux machine or Kubernetes cluster. Replace placeholders, verify package availability, and check local help before running destructive or host-level commands. The kubeadm section is a setup roadmap rather than a full distribution-specific multi-node installation script.
