# Essential Minikube Commands

Minikube is a tool that runs a single-node Kubernetes cluster on your local machine. It's great for learning, development, and testing Kubernetes applications.

---

## Installation

| Command | Description |
|---------|-------------|
| `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64` | Download Minikube binary (Linux). |
| `sudo install minikube-linux-amd64 /usr/local/bin/minikube` | Install Minikube to system path. |
| `minikube version` | Verify installation and show version. |

---

## Cluster Lifecycle

| Command | Description |
|---------|-------------|
| `minikube start` | Start a new cluster with default settings. Downloads images on first run. |
| `minikube start --driver=docker` | Start using Docker as the VM driver. Most common option. |
| `minikube start --driver=virtualbox` | Start using VirtualBox as the driver. |
| `minikube start --driver=kvm2` | Start using KVM (Linux native virtualization). |
| `minikube start --cpus=4 --memory=8192` | Start with custom resources (4 CPUs, 8GB RAM). |
| `minikube start --kubernetes-version=v1.28.0` | Start with a specific Kubernetes version. |
| `minikube stop` | Stop the cluster. Preserves state for later restart. |
| `minikube pause` | Pause the cluster (uses less resources than running). |
| `minikube unpause` | Resume a paused cluster. |
| `minikube delete` | Delete the cluster completely. Removes all data. |
| `minikube delete --all` | Delete ALL Minikube clusters and profiles. |

---

## Cluster Status & Info

| Command | Description |
|---------|-------------|
| `minikube status` | Show cluster status (host, kubelet, apiserver, kubeconfig). |
| `minikube ip` | Get the IP address of the Minikube VM. Needed for accessing services. |
| `minikube ssh` | SSH into the Minikube VM for debugging. |
| `minikube logs` | View Minikube logs. Useful for troubleshooting startup issues. |
| `minikube logs -f` | Follow logs in real-time. |
| `minikube kubectl -- <command>` | Run kubectl commands through Minikube's bundled kubectl. |

---

## Profiles (Multiple Clusters)

Minikube supports running multiple clusters using profiles.

| Command | Description |
|---------|-------------|
| `minikube start -p dev` | Create/start a cluster named "dev". |
| `minikube start -p staging` | Create/start a separate cluster named "staging". |
| `minikube profile list` | List all Minikube profiles/clusters. |
| `minikube profile dev` | Switch the active profile to "dev". |
| `minikube delete -p dev` | Delete a specific profile. |
| `minikube stop -p staging` | Stop a specific cluster. |

---

## Addons

Addons extend Minikube with additional functionality.

| Command | Description |
|---------|-------------|
| `minikube addons list` | List all available addons and their status. |
| `minikube addons enable <addon>` | Enable an addon. |
| `minikube addons disable <addon>` | Disable an addon. |

### Essential Addons

| Addon | Command | Description |
|-------|---------|-------------|
| **dashboard** | `minikube addons enable dashboard` | Kubernetes web UI. |
| **ingress** | `minikube addons enable ingress` | NGINX ingress controller for HTTP routing. |
| **ingress-dns** | `minikube addons enable ingress-dns` | DNS for ingress on macOS/Windows. |
| **metrics-server** | `minikube addons enable metrics-server` | Enable `kubectl top` commands. |
| **storage-provisioner** | `minikube addons enable storage-provisioner` | Dynamic persistent volume provisioning. |
| **registry** | `minikube addons enable registry` | Private Docker registry inside the cluster. |
| **metallb** | `minikube addons enable metallb` | Load balancer for bare-metal clusters. |
| **nvidia-gpu-device-plugin** | `minikube addons enable nvidia-gpu-device-plugin` | Enable NVIDIA GPU support. |

---

## Dashboard

| Command | Description |
|---------|-------------|
| `minikube dashboard` | Open the Kubernetes dashboard in your default browser. |
| `minikube dashboard --url` | Print the dashboard URL without opening a browser. |

---

## Accessing Services

Minikube has special commands for accessing services since it runs in a VM.

| Command | Description |
|---------|-------------|
| `minikube service <service-name>` | Open a service in your browser. Creates a tunnel automatically. |
| `minikube service <service-name> --url` | Get the URL for a service without opening browser. |
| `minikube service list` | List all services and their URLs. |
| `minikube tunnel` | Create a network tunnel for LoadBalancer services. **Keep running in a terminal.** |

**Important:** For `LoadBalancer` type services, you MUST run `minikube tunnel` in a separate terminal to get an external IP.

---

## Docker Integration

Use Minikube's Docker daemon to build images directly inside the cluster (no registry needed).

| Command | Description |
|---------|-------------|
| `eval $(minikube docker-env)` | Configure your shell to use Minikube's Docker daemon. |
| `docker build -t myapp:local .` | Build an image directly in Minikube (after running the above). |
| `eval $(minikube docker-env -u)` | Unset and return to your local Docker daemon. |

After configuring docker-env, use `imagePullPolicy: Never` in your manifests:
```yaml
spec:
  containers:
  - name: myapp
    image: myapp:local
    imagePullPolicy: Never
```

---

## File Mounting

Mount local directories into the Minikube VM.

| Command | Description |
|---------|-------------|
| `minikube mount /local/path:/vm/path` | Mount a local directory into the VM. Keep running in a terminal. |
| `minikube mount /home/user/data:/data --uid 1000` | Mount with specific user ID. |

---

## Node Management (Multi-node)

| Command | Description |
|---------|-------------|
| `minikube start --nodes 3` | Start a multi-node cluster with 3 nodes. |
| `minikube node add` | Add a worker node to an existing cluster. |
| `minikube node delete <name>` | Remove a node from the cluster. |
| `minikube node list` | List all nodes in the cluster. |

---

## Cache Management

Pre-load images to speed up pod creation.

| Command | Description |
|---------|-------------|
| `minikube cache add nginx:latest` | Cache an image for faster access. |
| `minikube cache list` | List cached images. |
| `minikube cache delete nginx:latest` | Remove an image from cache. |
| `minikube image load myimage:tag` | Load a local Docker image into Minikube. |
| `minikube image build -t myimage:tag .` | Build an image directly in Minikube (alternative to docker-env). |

---

## Configuration

| Command | Description |
|---------|-------------|
| `minikube config view` | View current configuration. |
| `minikube config set cpus 4` | Set default CPUs for new clusters. |
| `minikube config set memory 8192` | Set default memory (in MB) for new clusters. |
| `minikube config set driver docker` | Set default driver. |
| `minikube config unset cpus` | Remove a configuration setting. |

---

## GPU Support

| Command | Description |
|---------|-------------|
| `minikube start --driver=docker --gpus all` | Start with GPU support (Docker driver only). |
| `minikube addons enable nvidia-gpu-device-plugin` | Enable NVIDIA device plugin addon. |

---

## Troubleshooting

| Command | Description |
|---------|-------------|
| `minikube status` | First check — shows component status. |
| `minikube logs` | View Minikube and Kubernetes logs. |
| `minikube ssh` | SSH into the VM for manual inspection. |
| `minikube ssh -- docker ps` | Check containers running inside the VM. |
| `minikube update-check` | Check if a newer Minikube version is available. |
| `minikube delete && minikube start` | Nuclear option — recreate the cluster from scratch. |

### Common Issues

```bash
# If cluster won't start
minikube delete
minikube start --driver=docker

# If services aren't accessible
minikube tunnel  # Keep running in separate terminal

# Check what's happening inside
minikube ssh
docker ps
exit

# Free up disk space
minikube ssh -- docker system prune -a

# Reset everything
minikube delete --all --purge
```

---

## Comparison: Minikube vs MicroK8s

| Feature | Minikube | MicroK8s |
|---------|----------|----------|
| **Platform** | Cross-platform (Linux, macOS, Windows) | Linux (snap package) |
| **Driver** | Multiple (Docker, VirtualBox, KVM, etc.) | Native (no VM on Linux) |
| **Resource Usage** | Higher (VM overhead) | Lower (runs directly) |
| **Multi-node** | Supported | Supported |
| **Best For** | Local development, testing | Edge, IoT, production-like |
| **kubectl** | Bundled or uses system kubectl | Bundled (`microk8s kubectl`) |

---

## Quick Start Workflow

```bash
# Start cluster
minikube start --driver=docker --cpus=4 --memory=8192

# Enable useful addons
minikube addons enable dashboard
minikube addons enable ingress
minikube addons enable metrics-server

# Use Minikube's Docker (optional - avoids pushing to registry)
eval $(minikube docker-env)

# Build and deploy
docker build -t myapp:local .
kubectl apply -f deployment.yaml

# Access your app
minikube service myapp

# Open dashboard
minikube dashboard

# When done
minikube stop
```

---

## Useful Aliases

```bash
alias mk='minikube'
alias mks='minikube start'
alias mkstop='minikube stop'
alias mkdel='minikube delete'
alias mkst='minikube status'
alias mkip='minikube ip'
alias mksvc='minikube service'
alias mktun='minikube tunnel'
```
