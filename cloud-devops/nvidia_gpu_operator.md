# NVIDIA GPU Operator Guide

Managing GPUs in Kubernetes is hard. You need the NVIDIA Driver, the Container Toolkit, the Device Plugin, and Monitoring tools. The GPU Operator automates all of this.

## Core Concepts

### 1. The Operator Pattern
An Operator extends Kubernetes. It's software that knows how to manage a specific application (in this case, GPUs).

### 2. Components Managed
*   **NVIDIA Driver**: Installs the kernel modules on the node (so you don't have to manually SSH and install drivers).
*   **Container Toolkit**: Allows Docker/Containerd to "see" the GPU.
*   **Device Plugin**: Tells K8s "I have 1 GPU available" so the scheduler works.
*   **DCGM Exporter**: Exports metrics (Temperature, Utilization) to Prometheus.

## How to use it (Helm)

The standard installation is via Helm.

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update

# Install Namespace
kubectl create ns gpu-operator

# Install Operator
helm install --wait --generate-name \
     -n gpu-operator --create-namespace \
     nvidia/gpu-operator
```

### Requesting a GPU in a Pod
Once installed, you just request it like CPU or RAM:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  containers:
    - name: cuda-container
      image: nvidia/cuda:11.0-base
      resources:
        limits:
          nvidia.com/gpu: 1 # Request 1 GPU
```

## Why use it?
*   **Day 2 Operations**: If you upgrade your K8s node Kernel, the driver might break. The Operator handles recompiling/reinstalling drivers automatically.
*   **Heterogeneous Clusters**: It handles nodes *with* GPUs and nodes *without* GPUs gracefully.
