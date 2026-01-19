# MicroK8s Command Reference

Canonical's lightweight Kubernetes for workstations and edge / IoT.

## 1. Core Management

| Command | Description |
| :--- | :--- |
| `microk8s status` | Check if running. |
| `microk8s start` | Start cluster (starts systemd services). |
| `microk8s stop` | Stop cluster (save battery). |
| `microk8s kubectl` | The wrapped kubectl. (Alias this to `mkctl` or `k`). |

## 2. Addons (Batteries Included)
MicroK8s comes with pre-packaged extensions.

| Command | Description |
| :--- | :--- |
| `microk8s enable dns` | **Essential**. Enables CoreDNS (Service discovery). |
| `microk8s enable dashboard` | Enables Web UI. |
| `microk8s enable storage` | Enables `hostpath` storage class (for PVCs). |
| `microk8s enable ingress` | Enables Nginx Ingress Controller. |
| `microk8s enable registry` | Runs a private Docker registry on `localhost:32000`. |
| `microk8s enable gpu` | **Deep Learning**. Enables NVIDIA GPU Operator (requires drivers on host). |

## 3. Image Handling
Since MicroK8s uses `containerd`, it doesn't see your local Docker images by default.

*   **Import Image**: `microk8s ctr image import my-image.tar`
*   **Build & Push**:
    1.  `docker build -t localhost:32000/my-app:v1 .`
    2.  `docker push localhost:32000/my-app:v1`
    3.  YAML: `image: localhost:32000/my-app:v1`
