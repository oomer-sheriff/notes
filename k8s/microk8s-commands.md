# Essential MicroK8s Commands

MicroK8s is a lightweight, fast, and conformant Kubernetes distribution by Canonical. It's ideal for development, IoT, and edge deployments. It runs as a snap package on Linux.

---

## Installation & Setup

| Command | Description |
|---------|-------------|
| `sudo snap install microk8s --classic` | Install MicroK8s. The `--classic` flag gives it full system access. |
| `sudo snap install microk8s --classic --channel=1.28/stable` | Install a specific Kubernetes version. |
| `sudo usermod -aG microk8s $USER` | Add your user to the microk8s group (avoids needing sudo). |
| `newgrp microk8s` | Apply group changes without logging out. |
| `sudo chown -R $USER ~/.kube` | Fix kubeconfig permissions if needed. |

---

## Cluster Status & Control

| Command | Description |
|---------|-------------|
| `microk8s status` | Show cluster status, running services, and enabled addons. First command to run for troubleshooting. |
| `microk8s status --wait-ready` | Wait until the cluster is fully ready before returning. Useful in scripts. |
| `microk8s start` | Start the MicroK8s cluster if it's stopped. |
| `microk8s stop` | Stop the cluster gracefully. Frees up resources when not in use. |
| `microk8s reset` | Reset the cluster to a clean state. **Deletes all workloads!** |
| `microk8s inspect` | Generate a diagnostic tarball for troubleshooting. Creates a report in your current directory. |

---

## kubectl Access

MicroK8s includes its own kubectl. You can use it directly or configure the system kubectl.

| Command | Description |
|---------|-------------|
| `microk8s kubectl <command>` | Run kubectl commands through MicroK8s. |
| `microk8s kubectl get pods -A` | Example: List all pods across namespaces. |
| `microk8s config` | Print the kubeconfig file. Use this to configure external tools. |
| `microk8s config > ~/.kube/config` | Export kubeconfig so standard kubectl works with MicroK8s. |

**Tip:** Create an alias to avoid typing `microk8s kubectl`:
```bash
alias kubectl='microk8s kubectl'
```

---

## Addons Management

MicroK8s uses addons to enable optional features. This is one of its biggest advantages.

| Command | Description |
|---------|-------------|
| `microk8s enable <addon>` | Enable an addon. |
| `microk8s disable <addon>` | Disable an addon. |
| `microk8s status` | See which addons are enabled/disabled. |

### Essential Addons

| Addon | Command | Description |
|-------|---------|-------------|
| **dns** | `microk8s enable dns` | CoreDNS for service discovery. **Enable this first!** |
| **dashboard** | `microk8s enable dashboard` | Kubernetes web UI for cluster management. |
| **storage** | `microk8s enable hostpath-storage` | Enable persistent volume support using host paths. |
| **ingress** | `microk8s enable ingress` | NGINX ingress controller for HTTP routing. |
| **metallb** | `microk8s enable metallb:10.64.140.43-10.64.140.49` | Load balancer for bare metal. Specify an IP range. |
| **registry** | `microk8s enable registry` | Private Docker registry at localhost:32000. |
| **metrics-server** | `microk8s enable metrics-server` | Enable `kubectl top` for resource monitoring. |
| **gpu** | `microk8s enable gpu` | NVIDIA GPU support for workloads. |
| **helm3** | `microk8s enable helm3` | Helm package manager for Kubernetes. |
| **cert-manager** | `microk8s enable cert-manager` | Automatic TLS certificate management. |
| **prometheus** | `microk8s enable prometheus` | Monitoring stack with Grafana. |

### Enable Multiple Addons at Once

```bash
microk8s enable dns dashboard storage ingress metrics-server
```

---

## Dashboard Access

| Command | Description |
|---------|-------------|
| `microk8s dashboard-proxy` | Start a proxy to access the dashboard. Opens at https://127.0.0.1:10443. |
| `microk8s kubectl describe secret -n kube-system microk8s-dashboard-token` | Get the dashboard login token. |

**Quick access:**
```bash
# Get the token for dashboard login
microk8s kubectl create token default
```

---

## Private Registry

When the registry addon is enabled, you get a private registry at `localhost:32000`.

| Command | Description |
|---------|-------------|
| `microk8s enable registry` | Enable the built-in registry. |
| `docker tag myimage localhost:32000/myimage` | Tag an image for the MicroK8s registry. |
| `docker push localhost:32000/myimage` | Push the image to the registry. |

In your Kubernetes manifests, use:
```yaml
image: localhost:32000/myimage:latest
```

---

## High Availability (Multi-node)

MicroK8s supports clustering multiple nodes together.

| Command | Description |
|---------|-------------|
| `microk8s add-node` | Generate a join command for adding another node. Run on the main node. |
| `microk8s join <connection-string>` | Join this node to an existing cluster. Run on the new node. |
| `microk8s remove-node <node-name>` | Remove a node from the cluster. |
| `microk8s leave` | Leave the cluster (run on the node you want to remove). |

---

## Upgrades & Channels

| Command | Description |
|---------|-------------|
| `sudo snap refresh microk8s --channel=1.29/stable` | Upgrade to a specific Kubernetes version. |
| `sudo snap info microk8s` | See available channels and versions. |

---

## Troubleshooting

| Command | Description |
|---------|-------------|
| `microk8s inspect` | Generate diagnostics. Creates an inspection report tarball. |
| `microk8s status` | Check if services are running and addons are enabled. |
| `sudo journalctl -u snap.microk8s.daemon-kubelite` | View MicroK8s service logs. |
| `microk8s kubectl get events -A` | View cluster events for debugging. |
| `microk8s kubectl describe pod <name>` | Detailed pod info for troubleshooting. |
| `microk8s ctr images ls` | List images in the containerd cache. |

### Common Issues

```bash
# If microk8s is not running
microk8s start
microk8s status --wait-ready

# If DNS isn't working
microk8s disable dns
microk8s enable dns

# Reset everything if things are broken
microk8s reset
microk8s enable dns dashboard storage

# Check logs for errors
sudo journalctl -u snap.microk8s.daemon-kubelite -f
```

---

## GPU Support

| Command | Description |
|---------|-------------|
| `microk8s enable gpu` | Enable NVIDIA GPU operator. Installs drivers and device plugin. |
| `microk8s kubectl get pods -n gpu-operator-resources` | Check GPU operator pods. |
| `microk8s kubectl describe node \| grep nvidia` | Verify node has GPU resources. |

In your pod spec:
```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

---

## Useful Commands Summary

```bash
# Quick setup after fresh install
sudo snap install microk8s --classic
sudo usermod -aG microk8s $USER
newgrp microk8s
microk8s status --wait-ready
microk8s enable dns dashboard storage ingress metrics-server

# Export kubeconfig for standard kubectl
microk8s config > ~/.kube/config

# Alias for convenience
alias kubectl='microk8s kubectl'
alias mk='microk8s'
```
