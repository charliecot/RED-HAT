# Linux container-tools: practical command reference

Target: RHEL 9/10 family, AlmaLinux, Rocky Linux. Examples assume a normal Linux host with systemd and SELinux; WSL may lack some kernel features. Options vary by installed version. Commands are illustrative, not executed on your host.

## 1. Installation and discovery

```bash
sudo dnf install container-tools
rpm -qR container-tools
dnf repoquery --requires --resolve container-tools
rpm -q podman buildah skopeo criu udica crun runc conmon netavark aardvark-dns fuse-overlayfs containers-common
```

The meta-package installs a collection of tools, not a daemon or Kubernetes cluster. Check actual membership rather than assuming every supporting tool is installed. Use `rpm -ql PACKAGE` to list files, `rpm -qc PACKAGE` for packaged configuration files, and `rpm -q --whatprovides /usr/bin/podman` to identify ownership. On RHEL 8, module streams may also be relevant.

## 2. Podman — Pod Manager

Podman manages OCI images, containers and pods. Unlike the conventional Docker architecture, local Podman commands do not require a central privileged daemon. Rootless Podman uses user namespaces. A container is a process with isolated resources, not a complete VM. An image is a layered filesystem and metadata; a container adds a writable layer and runtime settings.

### 2.1 Syntax and global options

`podman [GLOBAL OPTIONS] COMMAND [OPTIONS] [ARGUMENTS]`

| Option | Meaning |
|---|---|
| `--help`, `-h` | Show help |
| `--version`, `-v` | Version (global context) |
| `--log-level=debug` | Detailed diagnostics |
| `--connection NAME` | Select configured remote connection |
| `--remote` | Use remote API |
| `--url URI` | Specify remote service URL |
| `--root PATH` | Override storage root (advanced) |
| `--runroot PATH` | Override temporary runtime storage |
| `--storage-driver DRIVER` | Override storage driver; incompatible stores may fail |
| `--runtime PATH` | Select OCI runtime |

```bash
podman --help
podman run --help
podman network create --help
man podman-run
podman version
podman info --debug
podman --log-level=debug info
```

### 2.2 Image management

```bash
podman search nginx
podman pull docker.io/library/nginx:alpine
podman images
podman image inspect docker.io/library/nginx:alpine
podman history docker.io/library/nginx:alpine
podman tag docker.io/library/nginx:alpine localhost/my-nginx:v1
```

Image reference: `registry/namespace/repository:tag`. Tags can change; digests identify immutable content. Fully qualified names prevent ambiguous registry resolution.

| Command | Options and purpose |
|---|---|
| `search` | `--limit N`, `--filter`, `--format`: search registry catalog |
| `pull` | `--arch`, `--os`, `--platform`, `--authfile`, `--policy`, `--tls-verify`: retrieve image; keep TLS verification enabled |
| `images` | `-a` all, `-q` IDs, `--digests`, `--filter`, `--format`, `--no-trunc` |
| `inspect` | `--format` Go template; `--type image` resolves ambiguity |
| `history` | `--no-trunc`, `--format`, `-q` layer history |
| `tag` | Add a reference to an existing image |
| `rmi` | `-f` force removal, `-a` all; destructive |
| `image prune` | Remove dangling images; `-a` includes unused tagged images |
| `image exists` | Exit status indicates local presence |
| `save` | `-o FILE`, `--format oci-archive` save image and metadata |
| `load` | `-i FILE` load image archive |
| `export` | `-o FILE` export container filesystem, not image history |
| `import` | Create image from filesystem archive |
| `diff` | Show changes to container filesystem |
| `commit` | Snapshot container changes into image; prefer reproducible builds |

```bash
podman images --filter dangling=true
podman images --format '{{.Repository}}:{{.Tag}} {{.Size}}'
podman save --format oci-archive -o nginx.tar localhost/my-nginx:v1
podman load -i nginx.tar
podman image exists localhost/my-nginx:v1 && echo present
```

### 2.3 Build images

Create a directory `web-lab`, with `index.html` containing `Hello from Podman` and a file named `Containerfile`:

```dockerfile
FROM docker.io/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

```bash
podman build -t localhost/web-lab:v1 -f Containerfile .
podman run -d --name web-lab -p 127.0.0.1:8080:80 localhost/web-lab:v1
curl http://127.0.0.1:8080
```

The dot is the build context. `EXPOSE` documents a port; it does not publish it. Use `.containerignore` or `.dockerignore` to exclude secrets, `.git`, virtual environments and unrelated files.

| Build option | Meaning |
|---|---|
| `-t NAME:TAG` | Name resulting image |
| `-f FILE` | Select Containerfile or Dockerfile |
| `--no-cache` | Rebuild without cached layers |
| `--pull=always` | Refresh base image |
| `--build-arg KEY=VALUE` | Build-time variable, not suitable for secrets |
| `--target STAGE` | Stop at named multi-stage target |
| `--platform linux/amd64` | Target platform; foreign RUN steps may require emulation |
| `--format oci` | OCI image format |
| `--layers` | Enable intermediate layer caching |
| `--secret id=NAME,src=FILE` | Temporary build secret, used with RUN secret mount |
| `--label KEY=VALUE` | Add metadata |
| `--network MODE` | Build RUN networking |
| `--iidfile FILE` | Write image ID to file |

Containerfile instructions: `FROM` base; `RUN` build command; `COPY` copy files; `ADD` copy with additional behaviors; `WORKDIR` working directory; `ENV` runtime defaults; `ARG` build variable; `USER` runtime identity; `CMD` default command/arguments; `ENTRYPOINT` executable; `LABEL` metadata; `HEALTHCHECK` health probe; `EXPOSE` documented port; `VOLUME` volume declaration. Prefer COPY to ADD unless extra behavior is needed. Do not embed credentials in layers.

### 2.4 Run, create and start containers

`run` creates and starts; `create` prepares without starting; `start` launches an existing container. The image name ends Podman's options; subsequent tokens specify the container command and arguments.

```bash
podman run --rm -it docker.io/library/alpine:latest sh
podman create --name demo -p 127.0.0.1:8081:80 docker.io/library/nginx:alpine
podman start demo
podman stop demo
podman start demo
podman restart demo
```

| Run option | Meaning |
|---|---|
| `-d` | Detached background execution |
| `-i` | Keep standard input open |
| `-t` | Allocate terminal |
| `--rm` | Remove container after exit |
| `--name NAME` | Human-readable name |
| `-p HOST:CONTAINER` | Publish port; default may bind all host interfaces |
| `-p 127.0.0.1:8080:80` | Publish only to loopback |
| `-P` | Publish exposed ports to random host ports |
| `-e KEY=VALUE` | Environment variable |
| `--env-file FILE` | Load variables from file; not a secret vault |
| `-v SRC:DST:OPTIONS` | Mount volume or host directory |
| `--mount type=bind,src=PATH,dst=PATH,ro` | Structured bind mount |
| `--network NAME` | Attach to network |
| `--ip ADDRESS` | Static IP on compatible network |
| `--dns ADDRESS` | Override DNS resolver |
| `--hostname NAME` | Container hostname |
| `--add-host NAME:IP` | Extra hosts entry |
| `--user UID:GID` | Container process identity |
| `--userns=keep-id` | Map invoking user into container |
| `--workdir PATH` | Runtime working directory |
| `--entrypoint COMMAND` | Override image entrypoint |
| `--restart POLICY` | no, on-failure, always, unless-stopped (see systemd below) |
| `--memory 512m` | Memory limit |
| `--cpus 0.5` | CPU quota |
| `--pids-limit 100` | Process limit |
| `--read-only` | Read-only root filesystem |
| `--tmpfs /tmp` | Writable temporary filesystem |
| `--cap-drop ALL` | Remove Linux capabilities |
| `--cap-add NAME` | Add only needed capability |
| `--security-opt no-new-privileges` | Prevent privilege escalation via exec |
| `--security-opt seccomp=FILE` | Select syscall policy |
| `--device PATH` | Expose host device; security-sensitive |
| `--privileged` | Broadly weakens isolation; avoid as routine fix |
| `--health-cmd COMMAND` | Health check command |
| `--health-interval 30s` | Check frequency |
| `--health-timeout 5s` | Check timeout |
| `--health-retries 3` | Failures before unhealthy |
| `--health-start-period 20s` | Startup grace period |
| `--secret NAME` | Mount Podman secret |
| `--log-driver DRIVER` | Select logging backend |
| `--label KEY=VALUE` | Attach metadata |
| `--pull POLICY` | Image pull policy |

### 2.5 Lifecycle and investigation

| Command | Options / subcommands |
|---|---|
| `ps` / `container ls` | `-a` all, `-q` IDs, `-s` sizes, `--filter`, `--format`, `--no-trunc` |
| `start` | `-a` attach, `-i` interactive, `--all` |
| `stop` | `-t SECONDS` grace period, `-a` all |
| `restart` | `-t SECONDS`, `--all` |
| `kill` | `--signal TERM` or KILL; immediate signal, not normal shutdown |
| `pause` / `unpause` | Freeze/resume container processes |
| `wait` | Wait for exit or supported condition |
| `rm` | `-f` force, `-a` all, `-v` remove associated anonymous volumes; destructive |
| `exec` | `-it`, `-u USER`, `-w DIR`, `-e KEY=VALUE`, `-d` |
| `attach` | Attach to main process; detach using Ctrl-P Ctrl-Q by default |
| `logs` | `-f`, `--tail N`, `--since`, `--until`, `-t` timestamps |
| `inspect` | JSON state/config; `--format` template |
| `top` | Show container processes; descriptors such as pid, user, args |
| `stats` | Live usage; `--no-stream`, `--format`, `--all` |
| `port` | Published port mappings |
| `cp` | Copy files between container and host |
| `rename` | Rename container |
| `update` | Change supported resource limits |
| `healthcheck run` | Manually execute health probe |
| `container prune` | Remove stopped containers; destructive |

```bash
podman ps -a --filter status=exited
podman logs --tail 50 -t demo
podman logs -f demo
podman exec -it demo sh
podman exec demo nginx -t
podman top demo pid user args
podman stats --no-stream
podman inspect --format '{{.State.Status}}' demo
podman port demo
podman cp demo:/etc/nginx/nginx.conf ./nginx.conf
podman stop demo
podman rm demo
```

Ctrl-C exits foreground log following, not the detached container. `exec` needs a running container and an executable present in the image. Many minimal images have sh but not bash.

### 2.6 Networking

```bash
podman network create --subnet 10.89.20.0/24 --gateway 10.89.20.1 labnet
podman network ls
podman network inspect labnet
podman run -d --name webnet --network labnet docker.io/library/nginx:alpine
podman run --rm --network labnet docker.io/library/alpine:latest wget -qO- http://webnet
```

`network create`: `--driver bridge`, `--subnet`, `--gateway`, `--ip-range`, `--internal` (isolated network), `--ipv6`, `--disable-dns`, `--label`, `--opt` driver-specific options. Choose a subnet that does not overlap your LAN/VPN.

`network connect [--ip IP] [--alias NAME] NETWORK CONTAINER` adds membership; `disconnect NETWORK CONTAINER` removes membership; `inspect` reports configuration; `exists` checks existence; `rm` removes unused network; `prune` removes unused networks. `--force` may remove attached containers when deleting networks: check help first.

Network modes: bridge/custom named network; host (shares network namespace, less isolation); none (no configured network); pasta or slirp4netns (rootless connectivity, version-dependent); container:NAME (share another container's namespace). Aardvark DNS provides name resolution on DNS-enabled Netavark networks. Publishing ports is not needed for same-network traffic.

```bash
podman network connect labnet web-lab
podman network disconnect labnet web-lab
podman stop webnet
podman rm webnet
podman network rm labnet
```

### 2.7 Volumes, bind mounts and SELinux

Named volumes are managed by Podman; bind mounts expose an existing host path; tmpfs is temporary memory-backed storage.

```bash
podman volume create appdata
podman volume ls
podman volume inspect appdata
podman run --rm -v appdata:/data docker.io/library/alpine:latest sh -c 'echo hello > /data/message'
podman run --rm -v appdata:/data docker.io/library/alpine:latest cat /data/message
mkdir -p "$HOME/container-lab/html"
echo 'Hello bind mount' > "$HOME/container-lab/html/index.html"
podman run -d --name bindweb -p 127.0.0.1:8082:80 -v "$HOME/container-lab/html:/usr/share/nginx/html:ro,Z" docker.io/library/nginx:alpine
```

Mount suffixes: `ro` read only; `rw` read/write; `Z` private SELinux relabel; `z` shared relabel; `U` recursively changes ownership on host (use with caution). Never relabel broad system directories or your entire home. `--userns=keep-id` can help with UID mappings; use `podman unshare` to inspect rootless ownership. SELinux relabeling does not fix Unix permission errors.

Volume subcommands: `create --driver --opt --label`, `ls --filter --format -q`, `inspect --format`, `exists`, `rm`, `prune`, and where supported `export`, `import`, `mount`, `unmount`, `reload`. Removing a volume deletes its data. Back up databases with database-native tools before removal.

### 2.8 Rootless and rootful operation

```bash
id
grep "^$(id -un):" /etc/subuid /etc/subgid
podman info --format '{{.Host.Security.Rootless}}'
podman unshare cat /proc/self/uid_map
```

Normal `podman` uses your user store; `sudo podman` uses root's separate store. Default roots are usually `~/.local/share/containers/storage` and `/var/lib/containers/storage`. Do not mix them inadvertently. Low host ports may be restricted for rootless users; choose 8080/8443 rather than relaxing host security globally. Rootless containers still depend on kernel isolation and safe mounts.

### 2.9 Registry login, push and manifest lists

```bash
podman login quay.io
podman tag localhost/web-lab:v1 quay.io/YOUR_ACCOUNT/web-lab:v1
# Create repository / obtain write permission first.
podman push quay.io/YOUR_ACCOUNT/web-lab:v1
podman logout quay.io
```

`login --username USER --password-stdin --authfile FILE`; avoid passwords on the command line. `push --digestfile FILE --format FORMAT --authfile FILE --tls-verify=true`. `manifest create`, `add`, `inspect`, `remove`, `push --all`, `rm`: manage multi-platform image indexes. Building other architectures may require emulation or remote native builders.

### 2.10 Pods

A Podman pod groups containers sharing selected namespaces, normally including networking. Containers in a pod can communicate using localhost, and ports are published on the pod.

```bash
podman pod create --name webpod -p 127.0.0.1:8083:80
podman run -d --pod webpod --name podweb docker.io/library/nginx:alpine
podman run --rm --pod webpod docker.io/library/alpine:latest wget -qO- http://127.0.0.1
podman pod ps
podman pod inspect webpod
podman pod stop webpod
podman pod start webpod
podman pod stop webpod
podman pod rm webpod
```

Pod subcommands: `create --name --publish --network --share --infra --label`, `ps --filter --format -q`, `inspect`, `start`, `stop`, `restart`, `pause`, `unpause`, `kill`, `top`, `stats`, `rm`, `prune`, `exists`. Podman pods are local, not a Kubernetes scheduler.

### 2.11 Secrets

```bash
read -rsp 'Demo secret: ' DEMO_SECRET; echo
printf '%s' "$DEMO_SECRET" | podman secret create demo-secret -
unset DEMO_SECRET
podman secret ls
podman secret inspect demo-secret
podman run --rm --secret demo-secret docker.io/library/alpine:latest sh -c 'test -s /run/secrets/demo-secret && echo Secret-present'
podman secret rm demo-secret
```

`secret create --driver DRIVER --label KEY=VALUE`; `secret ls --filter --format`; `inspect`, `exists`, `rm`. Run supports secret mount attributes including target, uid, gid, mode; env exposure is possible but less desirable. Do not assume default secret storage encrypts data at rest.

### 2.12 Compose

`podman compose` delegates to a separately installed Compose provider. Check `podman compose version` and provider availability. Example compose.yaml:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    ports:
      - '127.0.0.1:8084:80'
    volumes:
      - ./html:/usr/share/nginx/html:ro,Z
```

Create html/index.html first. `podman compose up -d`, `ps`, `logs -f`, `exec web sh`, `stop`, `start`, `down`, `config`, `pull`, `build`; `up --build`, `up --force-recreate`, `down -v` (deletes volumes). Provider behavior varies.

### 2.13 Quadlet and systemd

For persistent rootless services, create `~/.config/containers/systemd/web.container`:

```ini
[Unit]
Description=Web container
[Container]
Image=docker.io/library/nginx:alpine
ContainerName=quadlet-web
PublishPort=127.0.0.1:8085:80
[Service]
Restart=on-failure
[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user start web.service
systemctl --user status web.service
journalctl --user -u web.service -f
```

For startup without login, `sudo loginctl enable-linger "$USER"` if appropriate. Quadlet generated services use the source file's Install section, not normal enable on generated units. System-wide files go in `/etc/containers/systemd/`. Other Quadlet types include `.pod`, `.volume`, `.network`, `.kube`, `.image`, `.build` depending on version. `man podman-systemd.unit`. Prefer systemd restart policy over competing container restart mechanisms.

### 2.14 System, events and API

```bash
podman system df -v
podman events --since 1h --stream=false
podman system connection list
systemctl --user enable --now podman.socket
```

`system df` storage usage; `system prune` unused objects (`-a`, `--volumes` broaden destructive cleanup); `system reset` destroys entire local store; `system migrate` version/runtime migration; `system renumber` lock repair in specific cases; `system service` API server; `system connection add/list/default/remove` remote settings. Rootless API socket normally `$XDG_RUNTIME_DIR/podman/podman.sock`. Socket access gives substantial control over that user's containers and files; do not expose unauthenticated TCP endpoints.

`podman kube play FILE` runs supported Kubernetes YAML locally; `podman kube generate NAME` produces YAML for containers/pods; `podman kube down FILE` removes associated objects. Older versions may use `play kube` or `generate kube`. Not a full Kubernetes implementation.

Other command families vary: `artifact`, `auto-update`, `completion`, `container`, `farm`, `image`, `machine`, `mount`, `unmount`, `init`, `inspect`, `manifest`, `system`, `volume`, `trust` (image trust subcommand), `version`. Use installed help for the full list. `machine` is primarily useful on macOS/Windows where a Linux VM is needed.

## 3. Buildah — dedicated image builder

Buildah builds OCI images without needing a Docker daemon. Podman build uses Buildah technology internally. Buildah is especially useful for scripted builds without a Containerfile. Podman and Buildah normally share image storage when invoked by the same user with matching settings.

### 3.1 Containerfile build

```bash
buildah bud -t localhost/web-buildah:v1 -f Containerfile .
buildah images
podman run --rm -p 127.0.0.1:8086:80 localhost/web-buildah:v1
```

`bud` (build using Dockerfile) is an alias of `build`. Common options: `-t` tag, `-f` file, `--no-cache`, `--layers`, `--pull`, `--target`, `--build-arg`, `--secret`, `--platform`, `--format`, `--isolation` (OCI/rootless/chroot as supported). Use `buildah build --help` for exact flags.

### 3.2 Build without a Containerfile

```bash
ctr=$(buildah from docker.io/library/alpine:latest)
buildah run "$ctr" -- apk add --no-cache curl
buildah copy "$ctr" ./index.html /opt/index.html
buildah config --workingdir /opt --cmd '["cat","/opt/index.html"]' "$ctr"
buildah commit "$ctr" localhost/custom-alpine:v1
buildah rm "$ctr"
podman run --rm localhost/custom-alpine:v1
```

`from` creates a working container; `run` executes a build step; `copy` inserts files; `config` sets metadata; `commit` produces an image; `rm` cleans the working container. The `--` separates Buildah's options from the command to run.

| Command | Options and purpose |
|---|---|
| `from` | `--name`, `--pull`, `--platform`, `--authfile`: create build container |
| `run` | `--network`, `--volume`, `--env`, `--isolation`: execute build command |
| `copy` | `--chown UID:GID`, `--chmod MODE`: copy into build filesystem |
| `add` | Copy with additional URL/archive behavior; prefer copy for local files |
| `config` | `--env`, `--label`, `--user`, `--workingdir`, `--cmd`, `--entrypoint`, `--port`, `--volume`, `--author` |
| `commit` | `--format`, `--rm`, `--squash`: create image |
| `containers` | `--all`, `--quiet`, `--format`: list working containers |
| `images` | `--all`, `--quiet`, `--format`, `--filter`: list images |
| `inspect` | `--type image` or `container`, `--format`: inspect metadata |
| `mount` / `umount` | Access/unmount working filesystem |
| `push` | `--format`, `--authfile`, `--digestfile`: push image |
| `pull`, `tag`, `rmi`, `rm` | Retrieve, name, remove images or working containers |
| `manifest` | `create`, `add`, `inspect`, `remove`, `push`, `rm`: multi-arch images |
| `login`, `logout`, `info`, `version`, `prune` | Registry access, diagnostics and cleanup |

### 3.3 Filesystem mount example

For rootless overlay mounts, enter the user namespace first:

```bash
buildah unshare
ctr=$(buildah from docker.io/library/alpine:latest)
mnt=$(buildah mount "$ctr")
ls "$mnt"
mkdir -p "$mnt/opt"
echo 'built manually' > "$mnt/opt/message"
buildah umount "$ctr"
buildah commit "$ctr" localhost/manual:v1
buildah rm "$ctr"
exit
podman run --rm localhost/manual:v1 cat /opt/message
```

Never manipulate the storage driver's internal directories directly. Use reproducible Containerfiles for most projects; scripted Buildah is useful for specialized workflows.

## 4. Skopeo — registry and image transport tool

Skopeo can inspect and transfer images without creating running containers, and remote inspection does not require pulling all image layers into Podman. Useful for CI/CD, mirroring and verifying metadata.

### 4.1 Transports

`docker://registry/repo:tag` remote registry (not Docker daemon); `containers-storage:IMAGE` local Podman/Buildah store; `docker-archive:FILE` Docker image archive; `oci-archive:FILE` OCI archive; `oci:DIR:TAG` OCI layout directory; `dir:DIR` directory transport; `docker-daemon:IMAGE` Docker daemon store.

```bash
skopeo inspect docker://docker.io/library/nginx:alpine
skopeo inspect --format '{{.Digest}}' docker://docker.io/library/nginx:alpine
skopeo inspect --raw docker://docker.io/library/nginx:alpine
skopeo inspect --config docker://docker.io/library/nginx:alpine
```

`--raw` returns manifest/index; `--config` returns image configuration; `--format` extracts fields; `--no-tags` skips tag retrieval; global `--override-arch`, `--override-os` select platform; `--authfile` selects credentials.

### 4.2 Copy, sync and registry access

```bash
skopeo copy docker://docker.io/library/nginx:alpine containers-storage:localhost/nginx-copy:v1
skopeo copy containers-storage:localhost/nginx-copy:v1 oci-archive:nginx-copy.tar:v1
skopeo copy --all docker://docker.io/library/nginx:alpine docker://quay.io/YOUR_ACCOUNT/nginx:alpine
skopeo list-tags docker://docker.io/library/nginx
```

Last copy requires registry credentials and permission. `copy --all` preserves all platform images of an index; `--src-authfile`, `--dest-authfile` select credentials; `--src-tls-verify`, `--dest-tls-verify` control certificate checks (keep true); `--format oci` converts format where supported; `--preserve-digests` fails if conversion would alter digests; `--retry-times N`; `--digestfile FILE` records destination digest.

```bash
skopeo login quay.io
skopeo sync --src docker --dest dir docker.io/library/nginx:alpine ./mirror
skopeo logout quay.io
```

`sync --src docker|yaml|dir --dest docker|dir`, `--scoped` preserves registry/repository hierarchy, `--all` copies all architectures, `--dry-run` previews. `delete docker://REGISTRY/REPO:TAG` is destructive; registry must support deletion and authorize it. Tag deletion can affect other references depending on registry behavior. `standalone-sign` and `standalone-verify` support traditional image signature workflows; use installed manuals and organizational trust policies. Do not confuse digest inspection with signature verification.

## 5. CRIU — Checkpoint/Restore In Userspace

CRIU captures process memory, descriptors and other supported kernel state, then restores processes. Unlike an image, a checkpoint can preserve in-memory execution state. Useful for migration and specialized recovery, not a substitute for database backups. Kernel, privileges, CPU compatibility, runtime and network constraints apply; WSL/rootless environments may not support it.

```bash
criu --version
sudo criu check
sudo criu check --all
```

| Command / option | Meaning |
|---|---|
| `check` | Test kernel support |
| `dump -t PID -D DIR` | Save process tree to image directory |
| `restore -D DIR` | Restore saved process state |
| `pre-dump` | Prepare incremental memory checkpoint |
| `--leave-running` | Leave process alive after dump; consistency concerns |
| `--shell-job` | Permit certain terminal-connected process jobs |
| `--tcp-established` | Permit supported established TCP connections; network prerequisites |
| `--restore-detached` | Detach restored process |
| `-v4 -o FILE` | Verbose diagnostic logging |

Prefer Podman's integration for containers, using a disposable rootful lab on a supported host:

```bash
sudo podman run -d --name counter docker.io/library/alpine:latest sh -c 'i=0; while true; do echo "$i"; i=$((i+1)); sleep 2; done'
sudo podman logs --tail 5 counter
sudo podman container checkpoint counter
sudo podman container restore counter
sudo podman logs --tail 5 counter
sudo podman stop counter
sudo podman rm counter
```

`checkpoint --export FILE` exports checkpoint; `--leave-running` keeps running; `--keep` retains diagnostic files. `restore --import FILE`, `--name NAME` (where supported with import), `--keep`, `--tcp-established` (requires matching checkpoint configuration). Check `podman container checkpoint --help` and restore help. Checkpoint files may contain passwords, tokens and sensitive memory; protect and remove them securely.

## 6. Udica — container SELinux policy generator

Udica analyzes container configuration and generates a SELinux policy tailored to observed mounts, ports and capabilities. It does not prove that an application is safe. Requires SELinux policy tools and a compatible policy environment.

```bash
getenforce
sestatus
udica --help
podman inspect bindweb > bindweb.json
udica -j bindweb.json web_policy
```

`-j FILE` accepts inspection JSON; alternatively use a supported container ID with `-i`; `--help` shows options including container engine selection where supported. Review the generated CIL file and the exact semodule installation command printed by Udica (it may require base templates). Do not install unreviewed policies.

```bash
sudo semodule -l | grep web_policy
# After reviewing and installing the generated policy, recreate the container:
podman run --rm --security-opt label=type:web_policy.process docker.io/library/alpine:latest id
sudo ausearch -m AVC,USER_AVC -ts recent
ls -Zd "$HOME/container-lab/html"
# Remove policy when no containers depend on it:
sudo semodule -r web_policy
```

SELinux terminology: subject = process; object = file/socket/etc; type enforcement controls allowed operations. `:Z` and `:z` label files for containers; Udica creates a distinct process policy. Do not disable SELinux to solve a denial; inspect AVC logs and correct labels/permissions first.

## 7. crun and runc — low-level OCI runtimes

Both implement OCI runtime lifecycle operations. They consume an OCI bundle (`config.json` plus root filesystem) and establish namespaces, cgroups and process isolation. They do not pull images or provide registry workflows. crun is written in C; runc primarily in Go. Normally Podman invokes them for you.

```bash
podman info --format '{{.Host.OCIRuntime.Name}}'
crun --version
runc --version
podman --runtime /usr/bin/crun run --rm docker.io/library/alpine:latest echo hello
```

Only run installed runtimes. Common lifecycle subcommands: `spec` generates example config; `create --bundle DIR ID` creates runtime container; `start ID` starts; `run --bundle DIR ID` combines; `state ID` JSON status; `list` runtime instances; `exec ID COMMAND` runs process; `kill ID SIGNAL`; `delete ID`; `pause`/`resume`; `update` modifies resources. Global `--root DIR` selects runtime state directory; `--debug` logging (check exact syntax).

Use `crun spec --help`, `runc run --help`. A bare runtime bundle must be prepared correctly and can require privileges. Do not directly manipulate Podman-owned runtime instances: doing so can desynchronize Podman's state. Configure preferred runtime via containers.conf or Podman global `--runtime` rather than manually starting application containers.

## 8. conmon — container monitor

conmon is a helper between Podman and OCI runtime. It monitors the container process, handles terminal/stdio and logging, records exit status, and allows Podman CLI to exit while the container remains alive. Usually one monitor per running container; actual behavior depends on runtime/version.

```bash
conmon --version
conmon --help
ps -eo pid,ppid,user,args | grep '[c]onmon'
podman inspect --format '{{.State.Pid}}' web-lab
podman logs web-lab
```

Common internal flags (verify installed help): `-c` container ID, `-u` UUID, `-r` runtime path, `-b` bundle path, `-l` log path, `-p` PID file, `--exit-dir` exit status directory, `--log-level` diagnostic level. These are integration interfaces, not routine admin commands. Use `podman logs`, `wait`, `inspect`, `stop` instead of launching/killing conmon directly.

## 9. Netavark — networking backend

Netavark configures interfaces, IP addressing, routing, NAT and port forwarding for supported Podman networks. Podman invokes it automatically. Older releases may use CNI instead.

```bash
podman info --format '{{.Host.NetworkBackend}}'
netavark --version
netavark --help
podman network ls
podman network inspect podman
ip addr
ip route
ss -lntup
sudo nft list ruleset
```

Netavark internal subcommands commonly include `setup`, `teardown`, `version` and, depending on release, `update` and firewall-related operations. It consumes structured network configuration and namespace information from Podman. Do not call setup/teardown manually for Podman-managed networks. Use the network commands in section 2.6. Rootless networking may also involve pasta or slirp4netns. `--network pasta` and `--network slirp4netns` select modes if available. Rootless networks may not show host bridge devices in the initial network namespace.

## 10. Aardvark DNS — container DNS

Aardvark DNS supplies container-name resolution on DNS-enabled Netavark networks and forwards other queries as configured. It is not your host's system DNS replacement.

```bash
aardvark-dns --version
aardvark-dns --help
podman network create dns-lab
podman run -d --name dnsweb --network dns-lab docker.io/library/nginx:alpine
podman run --rm --network dns-lab docker.io/library/alpine:latest nslookup dnsweb
podman run --rm --network dns-lab docker.io/library/alpine:latest cat /etc/resolv.conf
podman stop dnsweb
podman rm dnsweb
podman network rm dns-lab
```

Internal options commonly include `--config` directory and `--port` DNS listener port; the `run` subcommand launches the service. Actual executable location may be under `/usr/libexec/podman/`; use `rpm -ql aardvark-dns`. Let Podman manage it. If name lookup fails, verify both containers share the same DNS-enabled network, inspect network configuration and review logs.

## 11. fuse-overlayfs — layered filesystem helper

Overlay storage combines read-only lower layers with writable upper layer and a merged view. Copy-on-write copies a file into the writable layer when modified. fuse-overlayfs provides overlay semantics through FUSE in environments where native overlay is unavailable or unsuitable, particularly some rootless installations.

```bash
fuse-overlayfs --version
fuse-overlayfs --help
podman info --format '{{.Store.GraphDriverName}}'
podman info --format '{{.Store.GraphRoot}}'
```

Optional independent lab (requires working FUSE; use a disposable empty directory):

```bash
mkdir -p "$HOME/fuse-lab"/{lower,upper,work,merged}
cd "$HOME/fuse-lab"
echo original > lower/message
fuse-overlayfs -o lowerdir=lower,upperdir=upper,workdir=work merged
cat merged/message
echo modified > merged/message
cat lower/message
cat upper/message
fusermount3 -u merged
```

`-o lowerdir=...` read-only layers (colon-separated for multiple); `upperdir` writable layer; `workdir` internal scratch space on same filesystem as upper; `-f` foreground; `-d` debug (verify help). `fusermount3 -u` unmounts. If the helper is absent, check FUSE packages. Avoid forcing fuse-overlayfs on an existing Podman store without a planned migration.

## 12. containers-common — shared configuration

This is a package of configuration defaults and related files, not a command. Check `rpm -ql containers-common` and `rpm -qc containers-common`.

| Configuration | Responsibility |
|---|---|
| `/usr/share/containers/containers.conf` | Vendor defaults |
| `/etc/containers/containers.conf` | Administrator runtime defaults |
| `~/.config/containers/containers.conf` | User overrides |
| `/etc/containers/storage.conf` | Storage driver and directories |
| `~/.config/containers/storage.conf` | User storage settings |
| `/etc/containers/registries.conf` | Registry search, mirrors, blocking |
| `/etc/containers/registries.conf.d/*.conf` | Registry configuration fragments |
| `/etc/containers/policy.json` | Image signature trust policy |
| `/etc/containers/certs.d/REGISTRY/` | Registry CA and client certificates |
| `/etc/containers/systemd/` | System Quadlet files |
| `~/.config/containers/systemd/` | User Quadlet files |

Actual paths and precedence vary by version and environment. Read `man containers.conf`, `man containers-storage.conf`, `man containers-registries.conf`, `man containers-policy.json`, `man containers-auth.json`.

Example user runtime settings in `~/.config/containers/containers.conf`:

```toml
[containers]
pids_limit = 512
log_driver = "journald"
[engine]
# runtime = "crun"  # uncomment only if installed and appropriate
```

Example administrator registry fragment `/etc/containers/registries.conf.d/20-lab.conf`:

```toml
unqualified-search-registries = ["docker.io"]
```

Prefer fully qualified references even with search defaults. For registry CAs, install the trusted CA under the correct registry host:port directory or configured system trust; never routinely use `--tls-verify=false`. Do not change policy.json to accept all signatures as a troubleshooting shortcut. Authentication files contain sensitive credentials; use appropriate permissions and credential helpers. Default rootless auth location can be temporary under XDG_RUNTIME_DIR.

## 13. Other supporting packages and tools

| Tool | Example | Purpose |
|---|---|---|
| shadow-utils / newuidmap / newgidmap | `grep "$USER:" /etc/subuid /etc/subgid` | Rootless subordinate identity mapping |
| passt / pasta | `pasta --help` | Rootless network connectivity |
| slirp4netns | `slirp4netns --help` | Alternative userspace rootless networking |
| catatonit | `podman run --init ...` | Reap child processes and forward signals |
| container-selinux | `rpm -q container-selinux` | SELinux container policy |
| crun/runc | `podman info` | OCI runtime selection |
| podman-docker | `docker --version` | Optional Docker CLI compatibility wrapper |
| podman-compose | `podman compose version` | Optional Compose provider |
| cockpit-podman | `sudo systemctl enable --now cockpit.socket` | Optional web management; restrict access |

Not all are included in container-tools. Check repositories before installation. Kubernetes additionally requires a CRI-compatible runtime such as CRI-O/containerd and cluster components; Podman alone is not Kubernetes.

## 14. Full practical lab: build, run, inspect, transfer

```bash
mkdir -p ~/container-practice && cd ~/container-practice
printf '<h1>Linux DevOps</h1>\n' > index.html
cat > Containerfile <<'CF'
FROM docker.io/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CF
buildah build -t localhost/practice:v1 .
podman network create practice-net
podman run -d --name practice --network practice-net -p 127.0.0.1:8090:80 localhost/practice:v1
curl http://127.0.0.1:8090
podman logs practice
podman inspect practice
podman stats --no-stream practice
skopeo inspect containers-storage:localhost/practice:v1
skopeo copy containers-storage:localhost/practice:v1 oci-archive:practice.tar:v1
podman stop practice
podman rm practice
podman network rm practice-net
```

For production use, pin reviewed image digests, scan for vulnerabilities, use non-root processes where supported, restrict capabilities, avoid publicly exposed databases and back up persistent data. The lab uses mutable tags for simplicity.

## 15. Troubleshooting and complete option discovery

| Symptom | Investigation |
|---|---|
| Image not found | `podman pull FULL_REFERENCE`, registry credentials, DNS |
| Container exits | `podman ps -a`, `podman logs NAME`, `podman inspect NAME` |
| Port unavailable | `podman port NAME`, `ss -lntp`, bind address and firewall |
| Permission denied | `id`, `ls -ldZ PATH`, `podman unshare`, `ausearch -m AVC -ts recent` |
| Disk full | `df -h`, `df -i`, `podman system df -v`; review before deleting |
| DNS fails | `podman network inspect`, container resolv.conf, same-network membership |
| Rootless fails | subuid/subgid, kernel user namespaces, storage and runtime diagnostics |
| Quadlet fails | `systemctl --user status NAME.service`, `journalctl --user -u NAME.service` |

To discover every option in your installed version (rather than relying on a static list):

```bash
podman --help
podman container --help
podman container checkpoint --help
podman image --help
podman network create --help
podman volume create --help
podman pod create --help
buildah --help
buildah config --help
skopeo --help
skopeo copy --help
criu --help
udica --help
crun --help
runc --help
conmon --help
netavark --help
aardvark-dns --help
fuse-overlayfs --help
```

For missing helper binaries, use `rpm -ql PACKAGE` to find their installed paths. Some helper utilities are internal interfaces rather than everyday CLI programs. The guide explains major practical options, not every version-specific flag. Local manuals are authoritative for your installation.

## References

- Red Hat RHEL 9 container guide: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/building_running_and_managing_containers/building_running_and_managing_containers
- Podman command reference: https://docs.podman.io/en/stable/Commands.html
- Podman run: https://docs.podman.io/en/latest/markdown/podman-run.1.html
- Buildah: https://github.com/containers/buildah
- Skopeo: https://github.com/containers/skopeo
- CRIU: https://criu.org/
- Udica: https://github.com/containers/udica
- OCI runtime specification: https://github.com/opencontainers/runtime-spec
- crun: https://github.com/containers/crun
- runc: https://github.com/opencontainers/runc
- conmon: https://github.com/containers/conmon
- Netavark: https://github.com/containers/netavark
- Aardvark DNS: https://github.com/containers/aardvark-dns
- fuse-overlayfs: https://github.com/containers/fuse-overlayfs

## 16. Docker Desktop to native Linux: command translation

Docker itself runs on Linux. You do not have to replace it with Podman. On RHEL-family systems, however, Podman is the usual distribution-provided engine. Docker Desktop bundles an engine, GUI, Compose and optional Kubernetes; on native Linux these are separate components. Docker Desktop on Linux also uses a VM, unlike native Podman or Docker Engine. Commands below use Bash, not PowerShell (use `$PWD`, `$(command)`, `export`, and `\` for line continuation).

### 16.1 Installation and engine management

```bash
sudo dnf install container-tools
podman version
podman info --debug
# Optional compatibility package; check repository availability first
sudo dnf install podman-docker
```

`podman-docker` can provide a `docker` command that invokes Podman. It is not Docker Engine and may conflict with an actual Docker CLI package. Do not install it blindly alongside Docker Engine. For native Docker Engine use the official installation instructions for your distribution: https://docs.docker.com/engine/install/ . On systems with Docker Engine installed:

```bash
sudo systemctl enable --now docker
sudo systemctl status docker
sudo journalctl -u docker -b
```

Podman does not need a continuously running daemon for normal CLI operations. For Docker API-compatible clients only:

```bash
systemctl --user enable --now podman.socket
systemctl --user status podman.socket
export DOCKER_HOST="unix://${XDG_RUNTIME_DIR}/podman/podman.sock"
# To return to your normal Docker client configuration:
unset DOCKER_HOST
```

The rootful socket is normally `/run/podman/podman.sock` and is managed with `sudo systemctl enable --now podman.socket`. Socket access grants substantial control over the corresponding engine; never expose it unauthenticated. Rootless and rootful images, containers and volumes are separate.

| Windows Docker Desktop operation | Native Linux representation |
|---|---|
| Start Docker Desktop | No startup required for native Podman; `systemctl start docker` for Docker Engine |
| Docker Desktop dashboard | Podman Desktop (optional), `podman ps`, `podman stats`, `podman events` |
| Docker Desktop settings | `containers.conf`, `storage.conf`, `registries.conf`; Docker Engine uses `/etc/docker/daemon.json` |
| Docker Desktop Kubernetes toggle | Create/select a real cluster using Minikube, kind, K3s, kubeadm or an existing remote cluster |
| Docker Desktop resource settings | Native engine uses Linux resources; apply per-container cgroup limits |
| Docker Desktop VM shell | Native Linux shell; no VM necessary for Podman |
| `docker context ls` | `podman system connection list` (remote engine connections, not identical contexts) |

### 16.2 Docker image command equivalents

| Docker command | Podman command | Meaning / important options |
|---|---|---|
| `docker search nginx` | `podman search docker.io/nginx` | Search registry; `--limit 10` limits results |
| `docker pull nginx:alpine` | `podman pull docker.io/library/nginx:alpine` | Download; `--platform linux/amd64` selects platform |
| `docker images -a` | `podman images -a` | Include intermediate images; `--no-trunc`, `--filter dangling=true`, `-q` |
| `docker build -t myapp:1 .` | `podman build -t myapp:1 .` | Build using current directory as context |
| `docker build -f Dockerfile --no-cache .` | `podman build -f Dockerfile --no-cache .` | Select build file and bypass cached layers |
| `docker build --build-arg APP_ENV=dev .` | `podman build --build-arg APP_ENV=dev .` | Supply build-time argument; do not put secrets in build args |
| `docker build --target runtime .` | `podman build --target runtime .` | Stop at named multi-stage build stage |
| `docker buildx build --platform ...` | `podman build --platform ...` / `podman manifest` | Not full Buildx parity; cross-architecture builds may need emulation |
| `docker tag myapp:1 registry.example.com/team/myapp:1` | `podman tag myapp:1 registry.example.com/team/myapp:1` | Add another image name |
| `docker login registry.example.com` | `podman login registry.example.com` | Authenticate; use `--password-stdin` for automation |
| `docker push registry.example.com/team/myapp:1` | `podman push registry.example.com/team/myapp:1` | Upload image |
| `docker logout registry.example.com` | `podman logout registry.example.com` | Remove stored authentication |
| `docker image inspect myapp:1` | `podman image inspect myapp:1` | Image metadata; `--format '{{.Id}}'` |
| `docker history myapp:1` | `podman history myapp:1` | Show image layers |
| `docker save -o app.tar myapp:1` | `podman save -o app.tar myapp:1` | Archive image layers and metadata |
| `docker load -i app.tar` | `podman load -i app.tar` | Restore image archive |
| `docker rmi myapp:1` | `podman rmi myapp:1` | Remove local image/tag |
| `docker image prune` | `podman image prune` | Remove dangling images; `-a` also removes unused tagged images |

Use fully qualified image names on Podman to avoid ambiguous short-name resolution. `save/load` preserves image layers; `export/import` works with a container filesystem and does not preserve full image history or volume contents.

### 16.3 Container lifecycle equivalents

| Docker | Podman | Meaning / options |
|---|---|---|
| `docker create --name web nginx:alpine` | `podman create --name web docker.io/library/nginx:alpine` | Create without starting |
| `docker run -d --name web -p 8080:80 nginx:alpine` | `podman run -d --name web -p 8080:80 docker.io/library/nginx:alpine` | Create and start, detached |
| `docker ps -a` | `podman ps -a` | All containers; `-q` IDs only, `--filter status=running` |
| `docker start web` | `podman start web` | Start existing container; `-a` attach |
| `docker stop -t 20 web` | `podman stop -t 20 web` | Graceful stop with timeout |
| `docker restart web` | `podman restart web` | Restart container |
| `docker kill --signal SIGTERM web` | `podman kill --signal SIGTERM web` | Send specified signal |
| `docker pause web` | `podman pause web` | Freeze processes (subject to host support) |
| `docker unpause web` | `podman unpause web` | Resume processes |
| `docker wait web` | `podman wait web` | Wait for exit and report exit code |
| `docker exec -it web sh` | `podman exec -it web sh` | Run interactive shell in existing container |
| `docker attach web` | `podman attach web` | Attach to main process streams; Ctrl-P Ctrl-Q normally detaches |
| `docker logs -f --tail 50 web` | `podman logs -f --tail 50 web` | Follow last 50 log lines; `--since`, `--timestamps` |
| `docker top web` | `podman top web` | Show processes; available column formats differ |
| `docker stats --no-stream` | `podman stats --no-stream` | Resource usage snapshot |
| `docker inspect web` | `podman inspect web` | Detailed metadata |
| `docker port web` | `podman port web` | Display published ports |
| `docker cp web:/etc/nginx/nginx.conf .` | `podman cp web:/etc/nginx/nginx.conf .` | Copy files |
| `docker diff web` | `podman diff web` | Filesystem changes |
| `docker rename web frontend` | `podman rename web frontend` | Change container name |
| `docker update --memory 512m web` | `podman update --memory 512m web` | Update supported resource limits |
| `docker rm web` | `podman rm web` | Remove stopped container; `-f` forces removal |
| `docker container prune` | `podman container prune` | Delete stopped containers; inspect first |
| `docker system df` | `podman system df` | Container storage usage |
| `docker system prune` | `podman system prune` | Remove unused resources; review prompts and avoid volume deletion without backups |
| `docker events` | `podman events` | Observe lifecycle events |

#### Important run options, one by one

```bash
podman run -d --name web \
  -p 127.0.0.1:8080:80 \
  --memory 256m --cpus 0.5 \
  --env APP_ENV=development \
  --security-opt no-new-privileges \
  docker.io/library/nginx:alpine
curl http://127.0.0.1:8080
```

- `-d`: detached mode. `-i`: keep stdin open; `-t`: allocate terminal; `--rm`: remove container on exit (not persistent service).
- `--name`: assign a stable name; `--hostname`: set the container hostname.
- `-p HOST_IP:HOST_PORT:CONTAINER_PORT`: publish a port; binding to loopback limits host-side access. `-P` publishes exposed ports automatically. `--expose` alone does not publish them.
- `--memory`: memory limit; `--cpus`: CPU capacity limit; `--pids-limit`: process count limit.
- `-e KEY=VALUE` / `--env-file FILE`: environment variables; environment values may be visible in inspection, so prefer appropriate secret mechanisms.
- `-u UID:GID`: process identity; `-w DIRECTORY`: working directory; `--entrypoint`: override image entrypoint.
- `--read-only`: read-only root filesystem; may require writable tmpfs or volumes. `--cap-drop ALL` removes capabilities; add only those required. `--privileged` disables many protections and should not be a routine fix.
- `--restart`: restart policy; on Linux use Quadlet/systemd for reliable service lifecycle at boot rather than assuming Docker Desktop behavior.
- `--pull=always|missing|never`: image pull behavior (check installed version for other values).

### 16.4 Networking and storage commands

| Docker | Podman | Explanation |
|---|---|---|
| `docker network ls` | `podman network ls` | List networks |
| `docker network create appnet` | `podman network create appnet` | Create isolated network |
| `docker network create --subnet 10.89.10.0/24 appnet` | `podman network create --subnet 10.89.10.0/24 appnet` | Choose non-overlapping subnet |
| `docker network inspect appnet` | `podman network inspect appnet` | Inspect subnet, gateway and DNS |
| `docker network connect appnet web` | `podman network connect appnet web` | Attach container |
| `docker network disconnect appnet web` | `podman network disconnect appnet web` | Detach container |
| `docker network rm appnet` | `podman network rm appnet` | Remove unused network |
| `docker volume create dbdata` | `podman volume create dbdata` | Create persistent volume |
| `docker volume ls` | `podman volume ls` | List volumes |
| `docker volume inspect dbdata` | `podman volume inspect dbdata` | Locate and inspect volume |
| `docker volume rm dbdata` | `podman volume rm dbdata` | Delete volume and its data (destructive) |
| `docker volume prune` | `podman volume prune` | Remove eligible unused volumes; inspect and back up first |

```bash
mkdir -p site
printf 'Hello from Linux\n' > site/index.html
podman run -d --name site -p 127.0.0.1:8081:80 \
  -v "$PWD/site:/usr/share/nginx/html:ro,Z" docker.io/library/nginx:alpine
curl http://127.0.0.1:8081
```

`-v SOURCE:DEST:OPTIONS` mounts storage; `ro` is read-only, `rw` read-write, `Z` private SELinux relabel, `z` shared relabel. Do not relabel sensitive system directories. A named volume uses a name instead of a host path. Podman rootless storage often needs UID mapping awareness (`podman unshare`, `--userns=keep-id` where suitable). Docker Desktop's `host.docker.internal` typically corresponds to Podman's `host.containers.internal` where available; verify DNS and host listener bindings rather than assuming these names always work. `localhost` inside a normal container refers to that container, not the host.

## 17. Docker Compose to Podman Compose

Modern Docker Compose uses `docker compose`; the older standalone spelling is `docker-compose`. Podman exposes `podman compose`, a wrapper around an external Compose provider (for example podman-compose or Docker Compose). `podman-compose` can also be invoked directly. Provider features and option compatibility vary. Podman itself is not a Compose implementation.

```bash
sudo dnf search podman-compose
# If available in your enabled repositories:
sudo dnf install podman-compose
podman compose version
podman compose --help
podman-compose --help
# Explicit provider for this command, if installed:
PODMAN_COMPOSE_PROVIDER=podman-compose podman compose version
```

If unavailable, consult your distribution's approved repositories or the provider's official installation instructions. Do not install packages from unknown repositories.

| Docker Compose | Podman representation | Meaning |
|---|---|---|
| `docker compose config` | `podman compose config` | Validate/render merged configuration; output may contain secrets |
| `docker compose config --services` | `podman compose config --services` | List service names |
| `docker compose up -d` | `podman compose up -d` | Create/start services detached |
| `docker compose up -d --build` | `podman compose up -d --build` | Build before startup |
| `docker compose up -d --force-recreate` | `podman compose up -d --force-recreate` | Recreate containers |
| `docker compose up -d --no-deps web` | `podman compose up -d --no-deps web` | Start selected service without dependencies |
| `docker compose build --no-cache web` | `podman compose build --no-cache web` | Rebuild selected image without cache |
| `docker compose pull` | `podman compose pull` | Download service images |
| `docker compose push` | `podman compose push` | Upload tagged service images |
| `docker compose ps -a` | `podman compose ps -a` | Project container status |
| `docker compose logs -f --tail 100 web` | `podman compose logs -f --tail 100 web` | Follow service logs |
| `docker compose exec web sh` | `podman compose exec web sh` | Execute in running service container |
| `docker compose run --rm web sh` | `podman compose run --rm web sh` | One-off service container |
| `docker compose stop web` | `podman compose stop web` | Stop selected service |
| `docker compose start web` | `podman compose start web` | Start existing service containers |
| `docker compose restart web` | `podman compose restart web` | Restart (does not apply changed YAML) |
| `docker compose down` | `podman compose down` | Remove project containers and default networks |
| `docker compose down -v` | `podman compose down -v` | Also delete project volumes (destructive) |
| `docker compose up -d --scale worker=3` | `podman compose up -d --scale worker=3` | Run multiple replicas if provider supports scaling |
| `docker compose -f compose.dev.yaml -p lab up -d` | `podman compose -f compose.dev.yaml -p lab up -d` | Select file and project name |

Other useful provider-dependent commands/options: `--env-file`, `--profile`, `--remove-orphans`, `ps --format`, `exec -T` (disable TTY for scripts), `run --no-deps`, `up --wait` (Docker Compose; verify provider support). Fixed `container_name` or fixed published host ports can prevent scaling. Use `podman compose COMMAND --help` to verify support.

### 17.1 Practical Compose example (web + Redis)

Create `compose.yaml` in a new directory:

```yaml
services:
  web:
    image: docker.io/library/nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    networks: [appnet]
  redis:
    image: docker.io/library/redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    networks: [appnet]
networks:
  appnet: {}
volumes:
  redisdata: {}
```

```bash
podman compose config
podman compose up -d
podman compose ps
curl http://127.0.0.1:8080
podman compose exec redis redis-cli ping
podman compose logs --tail 20
podman compose down
```

Expected Redis response: `PONG`. This is a networking/storage demonstration; Nginx does not use Redis automatically. Redis has no published host port. `services` declares workloads, `image` selects image, `ports` publishes to host, `command` overrides the default command, `networks` connects services and `volumes` persist data. Other common keys: `build: {context: ., dockerfile: Containerfile}`, `environment`, `env_file`, `depends_on`, `healthcheck`, `restart`. Startup order does not automatically guarantee readiness; use health checks and application retry logic. A Compose file can generally be reused with Docker Compose by substituting the command, but test provider compatibility.

## 18. Kubernetes on Linux: what changes and what remains the same

`kubectl` is the same command on Windows and Linux. Kubernetes is an orchestrator with an API server, scheduler, controllers and kubelet. Podman is a local container engine, not a Kubernetes cluster or a CRI runtime. Kubernetes normally uses containerd or CRI-O through CRI. Images built with Podman can run in Kubernetes when available to its runtime (usually by pushing to a registry).

| Component | Native Linux representation |
|---|---|
| Docker Desktop Kubernetes | Minikube, kind, K3s, kubeadm, or remote cluster |
| kubectl.exe | `kubectl` Linux executable |
| `%USERPROFILE%\\.kube\\config` | `$HOME/.kube/config` |
| PowerShell `$env:KUBECONFIG=...` | `export KUBECONFIG="$HOME/.kube/config"` |
| Docker Desktop kubeconfig context | `kubectl config get-contexts`, `kubectl config use-context NAME` |
| Kubernetes node container operations | `crictl` against the node's CRI socket, not `podman ps` |
| Docker Desktop local images | Push to registry or use cluster-specific image import |

### 18.1 Choose a cluster and install the right tools

- Existing Docker Desktop cluster: install only a compatible Linux `kubectl`, obtain an accessible kubeconfig and verify API connectivity. Do not assume Windows' loopback endpoint works from a separate Linux machine.
- Minikube: install Minikube and kubectl from official instructions. With Podman installed, `minikube start --driver=podman --container-runtime=containerd` is a possible lab path; check driver support, rootless prerequisites and permissions first. `minikube status`, `minikube stop`, `minikube delete` (destructive), `minikube dashboard`, `minikube image load IMAGE` (check image source/archive options).
- kind: install kind and a supported container engine. For supported rootless Podman setups, `KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster --name lab`; use `kind get clusters`, `kind delete cluster --name lab`, `kind load image-archive app.tar --name lab`. Verify rootless cgroup prerequisites.
- K3s: install via official K3s instructions on a Linux lab server; bundles a runtime and cluster components. `sudo systemctl status k3s`, `sudo k3s kubectl get nodes`; protect `/etc/rancher/k3s/k3s.yaml` as an administrative credential.
- kubeadm: install kubeadm, kubelet, kubectl, and a supported CRI runtime from appropriate repos; configure kernel/network settings, matching cgroup drivers, swap behavior, CNI, and cluster networking. This is not a one-command installation. Follow the official installation guide for your selected Kubernetes minor release.

For your modest two-core learning laptop, avoid running multiple clusters and engines simultaneously. A single small lab cluster or a remote Linux server is more practical.

### 18.2 kubectl command reference (same commands on Linux and Windows)

Syntax: `kubectl [global options] VERB RESOURCE [NAME] [options]`.

| Command | Meaning / options |
|---|---|
| `kubectl version --client` | Client version |
| `kubectl cluster-info` | API and cluster endpoints |
| `kubectl config get-contexts` | Available contexts |
| `kubectl config current-context` | Active cluster/user/namespace |
| `kubectl config use-context lab` | Switch context |
| `kubectl config set-context --current --namespace=dev` | Change default namespace |
| `kubectl get nodes -o wide` | Node health and extra columns |
| `kubectl get namespaces` | List namespaces |
| `kubectl create namespace dev` | Create namespace |
| `kubectl get pods -A` | Pods in all namespaces |
| `kubectl get pods -n dev -w` | Watch pods in dev |
| `kubectl get pods -l app=web` | Select label |
| `kubectl get pods --field-selector=status.phase=Running` | Select supported resource field |
| `kubectl get deploy,svc,pods` | List multiple resource kinds |
| `kubectl get pod POD -o yaml` | Full object YAML; `-o json`, `-o name`, `-o wide` also useful |
| `kubectl describe pod POD` | Conditions, details and events |
| `kubectl create deployment web --image=nginx:alpine` | Imperatively create deployment |
| `kubectl apply -f app.yaml` | Declaratively create/update resources |
| `kubectl apply -f manifests/` | Apply directory; `-R` recursively |
| `kubectl apply -k overlays/dev` | Apply Kustomize configuration |
| `kubectl diff -f app.yaml` | Compare manifest against live resources |
| `kubectl apply --dry-run=server -f app.yaml` | Server-side validation without persisting |
| `kubectl edit deployment web` | Edit live resource interactively |
| `kubectl patch deployment web --type=merge -p '{"spec":{"replicas":2}}'` | Partial update |
| `kubectl set image deployment/web nginx=nginx:alpine` | Update named container image; ensure name matches |
| `kubectl scale deployment/web --replicas=3` | Change desired replica count |
| `kubectl rollout status deployment/web` | Watch rollout |
| `kubectl rollout history deployment/web` | Revision history |
| `kubectl rollout undo deployment/web` | Roll back revision; `--to-revision=N` |
| `kubectl rollout restart deployment/web` | Replace pods through new rollout |
| `kubectl rollout pause deployment/web` | Pause deployment rollout |
| `kubectl rollout resume deployment/web` | Resume rollout |
| `kubectl logs POD -c CONTAINER --tail=50 -f` | Follow specific container logs |
| `kubectl logs POD --previous` | Logs of previous terminated container instance |
| `kubectl exec -it POD -c CONTAINER -- sh` | Shell inside existing container |
| `kubectl cp ./file POD:/tmp/file` | Copy files (requires tar in container) |
| `kubectl port-forward svc/web 8080:80` | Local access to service; default loopback binding |
| `kubectl expose deployment web --port=80 --target-port=80 --type=ClusterIP` | Create internal Service |
| `kubectl get endpointslices` | Inspect service backends |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Diagnose recent events |
| `kubectl top pods` | Resource metrics (requires metrics API) |
| `kubectl top nodes` | Node metrics |
| `kubectl auth can-i create deployments -n dev` | Check permissions |
| `kubectl label pod POD tier=frontend --overwrite` | Set label |
| `kubectl explain deployment.spec.template.spec.containers` | Schema help |
| `kubectl api-resources` | Discover available resource types |
| `kubectl delete -f app.yaml` | Delete resources defined in file |

Global options: `-n NAMESPACE`, `--context NAME`, `--kubeconfig FILE`, `--request-timeout=30s`, `-v=6` (verbose diagnostic logs; may expose sensitive information). `kubectl COMMAND --help` and `kubectl explain RESOURCE --recursive` provide full version-specific options. Always confirm context and namespace before deleting or changing resources.

### 18.3 Docker/Podman operations versus Kubernetes operations

| Operation | Podman/Docker | Kubernetes |
|---|---|---|
| Build image | `podman build -t app:1 .` | No native kubectl image build; use builder/CI |
| Run one container | `podman run ...` | `kubectl run web --image=nginx:alpine` (creates Pod) |
| Persistent replicated app | Compose / Quadlet | `kubectl create deployment ...` |
| List | `podman ps -a` | `kubectl get pods -A` |
| Inspect | `podman inspect web` | `kubectl describe pod POD`, `kubectl get pod POD -o yaml` |
| Logs | `podman logs -f web` | `kubectl logs -f POD -c CONTAINER` |
| Shell | `podman exec -it web sh` | `kubectl exec -it POD -- sh` |
| Restart | `podman restart web` | `kubectl rollout restart deployment/web` (replaces pods) |
| Stop service | `podman stop web` | `kubectl scale deployment/web --replicas=0` (for deployments, not all workloads) |
| Publish port | `podman run -p 8080:80 ...` | Service, Ingress/Gateway, or local port-forward |
| Network | `podman network create` | Cluster CNI networking; NetworkPolicy for supported traffic controls |
| Persistent volume | `podman volume create` | PersistentVolumeClaim + storage provisioner |
| Configuration | `--env-file` | ConfigMap and Secret references |
| Resource limit | `--memory`, `--cpus` | `resources.requests` and `resources.limits` |
| Remove | `podman rm web` | `kubectl delete deployment web` (deleting a managed Pod alone causes replacement) |

### 18.4 Same Nginx workload in Kubernetes YAML

Save as `web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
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
            - containerPort: 80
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
              port: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

```bash
kubectl create namespace container-lab
kubectl -n container-lab apply -f web.yaml
kubectl -n container-lab rollout status deployment/web
kubectl -n container-lab get pods,svc -o wide
kubectl -n container-lab port-forward svc/web 8080:80
# In another terminal: curl http://127.0.0.1:8080
# After stopping port-forward with Ctrl-C:
kubectl -n container-lab scale deployment/web --replicas=3
kubectl -n container-lab delete -f web.yaml
```

`replicas` sets desired instances; `selector` connects Deployment to Pods and Service to backends; `containerPort` describes the listening port (does not expose it on the host); `requests` guide scheduling, `limits` constrain runtime usage; `50m` CPU is 0.05 CPU; `Mi` is binary mebibytes; readiness controls whether a pod receives service traffic. ClusterIP is internal, NodePort exposes a node port subject to network configuration, LoadBalancer requires an implementation. Ingress/Gateway requires compatible controllers.

### 18.5 Podman Kubernetes YAML interoperability (not a cluster)

```bash
podman run -d --name kube-demo -p 127.0.0.1:8082:80 docker.io/library/nginx:alpine
podman kube generate kube-demo > local-pod.yaml
podman rm -f kube-demo
podman kube play local-pod.yaml
podman pod ps
podman ps
podman kube down local-pod.yaml
```

`kube generate` exports supported local resources to Kubernetes-style YAML; `kube play` runs supported YAML locally; `--replace` can recreate previously created objects, `--publish` maps ports where supported. Inspect YAML before reuse on a real cluster, especially host paths, ports, security settings and image availability. Not all Kubernetes kinds or behaviors are supported. It does not implement scheduling, controllers, Services or cluster-wide reconciliation like real Kubernetes. `podman pod create`, `podman pod start`, `podman pod stop`, `podman pod rm` manage local pods only.

### 18.6 Kubernetes node runtime troubleshooting and productivity

On a node with an installed CRI runtime, install matching `crictl` and configure the runtime endpoint in `/etc/crictl.yaml`. Example for a typical containerd installation (verify actual socket):

```yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
```

CRI-O commonly uses `/var/run/crio/crio.sock`; K3s can use a different socket. Then:

```bash
sudo crictl info
sudo crictl pods
sudo crictl ps -a
sudo crictl images
sudo crictl inspect CONTAINER_ID
sudo crictl logs CONTAINER_ID
sudo crictl stats
sudo journalctl -u kubelet -b
```

`crictl` is a node diagnostic tool; do not manually stop/delete Kubernetes-managed containers during routine administration because controllers and kubelet manage their state. `nerdctl --namespace k8s.io ps` is a containerd-specific diagnostic alternative if installed; `ctr` is a low-level containerd client. Neither replaces kubectl.

| Tool | Linux usage examples |
|---|---|
| Helm | `helm repo add NAME URL`, `helm repo update`, `helm upgrade --install RELEASE CHART -n dev --create-namespace`, `helm list -A`, `helm history RELEASE -n dev`, `helm rollback RELEASE REVISION -n dev` |
| Kustomize | `kubectl kustomize overlays/dev`, `kubectl apply -k overlays/dev` |
| K9s | `k9s -n dev`; interactive views `:pods`, `:deploy`, `:svc`, help `?`; confirm context before actions |
| kubectx / kubens | `kubectx`, `kubectx lab`, `kubens dev`; optional shortcuts for contexts/namespaces |
| Stern | `stern web -n dev --tail 50` follows matching pod logs |
| Bash completion | `source <(kubectl completion bash)`; `alias k=kubectl`; `complete -o default -F __start_kubectl k` after loading completion |

Install these separately using their official distribution instructions. They are not all in container-tools.

### 18.7 Linux firewall and troubleshooting checklist

```bash
podman ps -a
podman logs web
podman port web
ss -lntp
curl -v http://127.0.0.1:8080
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
getenforce
sudo ausearch -m AVC -ts recent
kubectl config current-context
kubectl get nodes
kubectl get pods -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Check port collision, host binding, firewall, DNS, image pull credentials, SELinux and rootless permissions before changing settings. Do not disable SELinux or the firewall as a general solution. A loopback-bound service is intentionally not accessible from remote hosts. To expose an intended service remotely, configure an appropriate listening address, firewall zone, authentication and TLS.

### Additional references for chapters 16–18

- Docker CLI: https://docs.docker.com/reference/cli/docker/
- Docker Compose CLI: https://docs.docker.com/reference/cli/docker/compose/
- Podman Compose: https://docs.podman.io/en/latest/markdown/podman-compose.1.html
- Podman kube play: https://docs.podman.io/en/latest/markdown/podman-kube-play.1.html
- Kubernetes kubectl: https://kubernetes.io/docs/reference/kubectl/
- Kubernetes quick reference: https://kubernetes.io/docs/reference/kubectl/quick-reference/
- Kubernetes CRI debugging: https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/
- Kubernetes kubeadm: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- Minikube: https://minikube.sigs.k8s.io/docs/
- kind: https://kind.sigs.k8s.io/
- K3s: https://docs.k3s.io/

The translations cover practical commands and major flags, not every version-specific option. Examples were not executed against your system; verify repository availability, provider compatibility, cluster context and local port availability before running them.
