# Red Hat Linux: Container and Kubernetes Tools

## 1. Introduction

Containers allow you to package an application together with the dependencies it needs to run.

For example, you can package:
- A Django application.
- A React application.
- A PostgreSQL database.
- A Redis service.

Kubernetes is used to manage containers across a cluster of machines. It handles tasks such as deploying applications, restarting failed containers, scaling applications and providing service discovery.

There are two main environments covered in this document:

1. Running containers and Kubernetes tools directly on Red Hat Linux.
2. Running containers and Kubernetes through Docker Desktop on Windows.

---

# PART A: WORKING DIRECTLY ON RED HAT LINUX

## 2. Understand the Red Hat container tools

Red Hat commonly provides these tools:

| Tool | Main purpose |
|---|---|
| Podman | Run and manage containers and pods. |
| Buildah | Build container images. |
| Skopeo | Inspect, copy and manage images in registries. |
| CRI-O | Container runtime designed for Kubernetes. |
| containerd | General-purpose container runtime that can be used by Kubernetes. |
| runc | Low-level runtime used to run containers. |
| crun | Alternative low-level container runtime. |
| kubectl | Communicate with a Kubernetes cluster. |
| Helm | Install and manage Kubernetes applications using charts. |
| oc | OpenShift command-line client. |

Do not confuse these tools:

- Podman is a container engine.
- Buildah builds images.
- Skopeo works with images and registries.
- CRI-O and containerd provide container runtime services for Kubernetes.
- kubectl communicates with Kubernetes. It does not run containers by itself.

## 3. Install the basic container tools

First, update your system:

```bash
sudo dnf update -y
```

Install the Red Hat container tools collection:

```bash
sudo dnf install container-tools -y
```

The `container-tools` package group/meta-package provides tools such as Podman, Buildah and Skopeo, together with required components.

You can also install them individually:

```bash
sudo dnf install podman buildah skopeo -y
```

Verify installation:

```bash
podman --version
buildah --version
skopeo --version
```

Check Podman's configuration:

```bash
podman info
```

### What each tool does

#### Podman

Podman runs and manages containers.

Examples:

```bash
podman pull docker.io/library/nginx
```

Download an image.

```bash
podman images
```

List downloaded images.

```bash
podman run -d --name webserver -p 8080:80 nginx
```

Run an Nginx container.

```bash
podman ps
```

List running containers.

```bash
podman ps -a
```

List all containers, including stopped ones.

```bash
podman stop webserver
podman start webserver
podman rm webserver
```

Stop, start and remove a container.

```bash
podman exec -it webserver bash
```

Open a shell inside the container, if Bash is installed in its image.

#### Buildah

Buildah is used to build container images.

Install it:

```bash
sudo dnf install buildah -y
```

Check:

```bash
buildah --version
```

Build an image from a Dockerfile or Containerfile:

```bash
buildah bud -t myapp:1.0 .
```

The dot means the current directory is the build context.

#### Skopeo

Skopeo works with images stored in container registries.

Install:

```bash
sudo dnf install skopeo -y
```

Inspect an image without downloading all its layers:

```bash
skopeo inspect docker://docker.io/library/nginx:latest
```

Copy an image between registries:

```bash
skopeo copy \
docker://docker.io/library/nginx:latest \
docker://quay.io/YOUR_ACCOUNT/nginx:latest
```

Replace the example account with your own registry account.

## 4. Optional: Docker command compatibility on Red Hat

Red Hat provides the `podman-docker` package.

Install it:

```bash
sudo dnf install podman-docker -y
```

It provides Docker-command compatibility by mapping supported Docker commands to Podman.

For example:

```bash
docker ps
docker images
docker run nginx
```

These commands use Podman compatibility; they do not install the original Docker Engine.

Important:

- Podman does not implement every Docker feature.
- Docker Swarm features are not provided by Podman.
- Do not assume that every Docker Compose or Docker API workflow will work identically.

For normal Podman learning, use the `podman` command directly.

## 5. Rootless containers

Rootless containers run under an ordinary Linux user instead of requiring the container engine to run as root.

This is an important security feature.

Check your user:

```bash
whoami
```

Try running a container without sudo:

```bash
podman run -d --name test-web -p 8080:80 nginx
```

Check it:

```bash
podman ps
```

If the command works, you are running the container as your normal user.

Check the subordinate user ID ranges:

```bash
cat /etc/subuid
cat /etc/subgid
```

These files help rootless container tools map user and group IDs inside containers to IDs on the host.

Do not manually change these ranges unless you understand the user namespace configuration.

## 6. Container image registries

A registry stores and distributes container images.

Common registries include:

- Docker Hub: `docker.io`
- Red Hat registry: `registry.redhat.io`
- Red Hat's public image registry: `registry.access.redhat.com`
- Quay: `quay.io`
- GitHub Container Registry: `ghcr.io`

Example:

```bash
podman pull docker.io/library/nginx:latest
```

List local images:

```bash
podman images
```

Log in to a registry:

```bash
podman login quay.io
```

Log out:

```bash
podman logout quay.io
```

Inspect an image:

```bash
skopeo inspect docker://docker.io/library/nginx:latest
```

Avoid downloading and running images from unknown publishers.

## 7. Container configuration files

Some important configuration locations include:

| Location | Purpose |
|---|---|
| `/etc/containers/registries.conf` | Registry search and configuration settings. |
| `/etc/containers/policy.json` | Image signature and trust policy. |
| `/etc/containers/storage.conf` | Container image and storage configuration. |
| `/etc/containers/containers.conf` | Default container settings. |
| `~/.config/containers/` | Per-user container configuration. |

Inspect a configuration:

```bash
cat /etc/containers/registries.conf
```

These files control different aspects of container operation. Do not change them without understanding the effect.

## 8. Install Kubernetes command-line tools

Kubernetes has a command-line tool called `kubectl`.

It lets you communicate with a Kubernetes cluster.

Examples:

```bash
kubectl get nodes
kubectl get pods
kubectl get services
kubectl get deployments
```

Important: Installing `kubectl` alone does not create a Kubernetes cluster.

It is only the client used to communicate with a cluster.

For a real cluster, you also need:
- A control plane.
- Worker nodes, unless you are running a single-node lab.
- A container runtime.
- A Kubernetes network solution.
- A Kubernetes-compatible runtime interface.

## 9. Understand Kubernetes container runtimes

Kubernetes needs a runtime that implements the Container Runtime Interface (CRI).

Two common choices are:

### A. containerd

A container runtime that Kubernetes can use through CRI.

### B. CRI-O

A runtime designed specifically for Kubernetes.

Important distinction:

Podman is not a CRI runtime for kubelet. Installing Podman does not automatically provide the runtime endpoint needed by a kubeadm Kubernetes cluster.

For a kubeadm lab, choose a compatible CRI runtime such as containerd or CRI-O and configure it according to the Kubernetes version and operating system.

## 10. Kubernetes packages for a native Red Hat lab

For an upstream Kubernetes cluster built with kubeadm, you will generally need:

| Package/tool | Purpose |
|---|---|
| `kubelet` | Runs on each node and manages pods assigned to it. |
| `kubeadm` | Initializes the control plane and joins nodes. |
| `kubectl` | Manages the cluster from the command line. |
| `containerd` or `CRI-O` | Runs containers for Kubernetes. |
| `cri-tools` | Provides tools such as `crictl` for inspecting CRI runtimes. |
| CNI plugin | Provides pod networking. |
| Helm | Installs applications using Kubernetes charts. |

These are not all supplied by the `container-tools` package.

For kubeadm, use the Kubernetes package repository and installation instructions for your chosen Kubernetes minor version. Use a compatible container runtime and follow the supported operating-system requirements.

Do not install arbitrary versions of kubelet, kubeadm and kubectl from unrelated repositories.

### Important commands after installation

Check kubelet:

```bash
systemctl status kubelet
```

Check Kubernetes versions:

```bash
kubeadm version
kubectl version --client
```

Check the runtime using CRI tools:

```bash
crictl info
```

The exact runtime socket may need to be configured in `crictl.yaml`.

## 11. Other Kubernetes tools worth learning

### Helm

Helm is a package manager for Kubernetes applications.

It installs applications using charts.

Examples:

```bash
helm version
helm repo list
helm search repo nginx
helm list -A
```

Add a chart repository:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### Kustomize

Kustomize helps customize Kubernetes YAML files without having to maintain separate copies for every environment.

Example:

```bash
kubectl kustomize .
```

### crictl

`crictl` communicates with a CRI-compatible runtime.

Examples:

```bash
crictl info
crictl images
crictl ps
crictl pods
```

### OpenShift CLI

Red Hat provides OpenShift, an enterprise Kubernetes platform.

Its command-line tool is:

```bash
oc
```

Examples:

```bash
oc version
oc login
oc get nodes
oc get pods -A
```

OpenShift is a separate platform; installing `oc` does not install an OpenShift cluster.

## 12. OpenShift or upstream Kubernetes?

Understand the difference:

| OpenShift | Upstream Kubernetes |
|---|---|
| Red Hat's enterprise Kubernetes platform. | The open-source Kubernetes project. |
| Uses the `oc` CLI. | Commonly uses `kubectl`. |
| Includes additional platform features and integrated services. | You assemble and configure the cluster components. |
| Often used in enterprise environments. | Commonly used for learning, custom clusters and many production platforms. |

If your goal is to understand Kubernetes itself, learn `kubectl`, pods, deployments, services, ConfigMaps, Secrets, volumes and namespaces first.

---

# PART B: USING DOCKER DESKTOP ON WINDOWS

## 13. Understand the architecture

When you install Docker Desktop on Windows, Docker Desktop provides the environment for running Linux containers.

A simplified architecture is:

```text
Windows 11
    |
    +-- Docker Desktop
    |       |
    |       +-- WSL 2 backend or another supported backend
    |       |
    |       +-- Docker Engine
    |       |
    |       +-- Container images
    |       |
    |       +-- Running containers
    |       |
    |       +-- Optional Kubernetes cluster
    |
    +-- PowerShell / Windows Terminal
            |
            +-- docker
            +-- kubectl
            +-- helm
```

You do not need to install Podman, Buildah, containerd or CRI-O on Windows just to use Docker Desktop.

Docker Desktop manages its own container environment.

## 14. Install and verify Docker Desktop

After installing Docker Desktop, start it.

Open PowerShell:

```powershell
docker --version
```

Check the Docker Engine:

```powershell
docker info
```

Check running containers:

```powershell
docker ps
```

Check downloaded images:

```powershell
docker images
```

Test Docker:

```powershell
docker run hello-world
```

If the test succeeds, Docker can download and run a container.

## 15. Tools you need when using Docker Desktop

| Tool | Needed? | Purpose |
|---|---|---|
| Docker Desktop | Yes | Provides the container engine and desktop management. |
| Docker CLI | Included | Runs Docker commands. |
| Docker Compose | Included with modern Docker Desktop | Defines multi-container applications. |
| kubectl | Needed for Kubernetes command-line work | Communicates with a Kubernetes cluster. |
| Helm | Recommended for Kubernetes | Installs applications using charts. |
| Kustomize | Useful | Customizes Kubernetes YAML. |
| Git | Recommended | Manages source code and project files. |
| VS Code | Recommended | Edits Dockerfiles and Kubernetes manifests. |

You do not need to install all these tools before starting.

Start with Docker Desktop, Docker CLI and Docker Compose.

## 16. Docker Compose

Docker Compose lets you define and run multiple containers using one YAML file.

For example, an application may contain:

- Django.
- PostgreSQL.
- Redis.

Create a file called:

```text
compose.yaml
```

Example:

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"

  database:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
```

Start the services:

```powershell
docker compose up -d
```

List containers:

```powershell
docker compose ps
```

View logs:

```powershell
docker compose logs
```

Stop the services:

```powershell
docker compose down
```

This is useful for learning multi-container application development before moving to Kubernetes.

## 17. Enable Kubernetes in Docker Desktop

Docker Desktop includes a local Kubernetes option.

The cluster is intended for local development and testing.

Steps:

1. Start Docker Desktop.
2. Open the Kubernetes view or Kubernetes settings.
3. Select the option to create or enable a cluster.
4. Choose a provisioning method if the version offers one.
5. Wait for the cluster to finish starting.
6. Verify the cluster.

Docker Desktop currently offers `kubeadm` and `kind` provisioning choices in its Kubernetes feature. The `kind` option supports multi-node local clusters; `kubeadm` provides a single-node cluster in this environment.

## 18. Verify Kubernetes

Open PowerShell:

```powershell
kubectl version
```

Check the current context:

```powershell
kubectl config current-context
```

For Docker Desktop, select its context if necessary:

```powershell
kubectl config use-context docker-desktop
```

Check nodes:

```powershell
kubectl get nodes
```

Check all pods:

```powershell
kubectl get pods -A
```

Check namespaces:

```powershell
kubectl get namespaces
```

If the node shows `Ready`, the local Kubernetes node is ready.

## 19. Kubernetes practice commands

Create a deployment:

```powershell
kubectl create deployment nginx --image=nginx
```

Check it:

```powershell
kubectl get deployments
```

Check pods:

```powershell
kubectl get pods
```

Expose it:

```powershell
kubectl expose deployment nginx --port=80 --type=NodePort
```

Check services:

```powershell
kubectl get services
```

Scale the deployment:

```powershell
kubectl scale deployment nginx --replicas=3
```

Delete the deployment:

```powershell
kubectl delete deployment nginx
```

Delete the service:

```powershell
kubectl delete service nginx
```

## 20. Install Helm on Windows

Helm is useful when you start deploying more complex applications.

If you use Windows Package Manager:

```powershell
winget install Helm.Helm
```

Check:

```powershell
helm version
```

Helm communicates with the Kubernetes cluster selected by your kubeconfig context.

## 21. Understand Docker Desktop and WSL 2

Docker Desktop can use WSL 2 as its backend.

WSL 2 provides a Linux environment on Windows.

You can check WSL:

```powershell
wsl --version
```

List distributions:

```powershell
wsl --list --verbose
```

Docker Desktop may use its own internal WSL distributions. You do not have to install a separate Linux distribution just to make Docker Desktop work.

You may install Ubuntu or another supported Linux distribution when you want to practise Linux commands separately.

Important:

- Docker Desktop manages its own Linux container environment.
- A WSL Ubuntu distribution is not the same thing as the Docker Engine.
- You can use Docker commands from PowerShell or an appropriately configured WSL terminal.

## 22. Which scenario should you use?

| Task | Native Red Hat | Windows with Docker Desktop |
|---|---|---|
| Run containers | Podman | Docker |
| Build images | Buildah or Podman | Docker build |
| Inspect/copy images | Skopeo | Docker CLI or registry tools |
| Run multiple containers | Podman Compose or another supported tool | Docker Compose |
| Kubernetes client | kubectl | kubectl |
| Local Kubernetes lab | Separate cluster setup | Docker Desktop Kubernetes |
| Enterprise Kubernetes | OpenShift or supported Kubernetes platform | Connect to a remote cluster |
| Container runtime | Podman engine for standalone containers; CRI-O/containerd for Kubernetes | Managed by Docker Desktop |

## 23. Recommended learning sequence

Learn these in order:

1. Understand images and containers.
2. Learn Podman or Docker commands.
3. Learn Dockerfiles and Containerfiles.
4. Learn image registries.
5. Learn container volumes.
6. Learn container networks.
7. Learn Docker Compose.
8. Learn Kubernetes architecture.
9. Learn pods and deployments.
10. Learn services and namespaces.
11. Learn ConfigMaps and Secrets.
12. Learn persistent volumes and claims.
13. Learn Ingress and networking.
14. Learn Helm.
15. Learn cluster administration and troubleshooting.

## 24. Important security considerations

- Avoid running every container as root.
- Use trusted container images.
- Avoid exposing database ports unnecessarily.
- Do not store passwords directly in image build files.
- Use Kubernetes Secrets carefully.
- Keep container images updated.
- Understand Linux capabilities and namespaces.
- Understand SELinux when running containers on Red Hat.
- Do not expose the Docker daemon socket to untrusted users.

## 25. Official documentation

- Red Hat container tools: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/building_running_and_managing_containers/
- Docker Desktop on Windows: https://docs.docker.com/desktop/setup/install/windows-install/
- Docker Desktop Kubernetes: https://docs.docker.com/desktop/use-desktop/kubernetes
- Kubernetes documentation: https://kubernetes.io/docs/
- Helm documentation: https://helm.sh/docs/

