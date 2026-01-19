# NVIDIA GPU Operator (Deep Dive)

The GPU Operator is the standard method for managing NVIDIA GPUs in Kubernetes. It uses the **Operator Pattern** to automate Day 1 (Installation) and Day 2 (Upgrades/Healing) operations.

## 1. The Stack (What gets installed)

The Operator deploys a set of Pods (DaemonSets) to every GPU node:

1.  **NFD (Node Feature Discovery)**:
    *   *Role*: Labels the node.
    *   *Effect*: `kubectl get node` shows `nvidia.com/gpu.product=Tesla-T4`. Essential for scheduling.
2.  **Driver Container**:
    *   *Role*: Compiles and installs the NVIDIA Kernel Module (`nvidia.ko`) *on the host*.
    *   *Benefit*: You don't need to pre-install drivers on your Base VM Image.
3.  **Container Toolkit (nvidia-docker)**:
    *   *Role*: A wrapper around `runc`. Allows the runtime to mount GPU devices (`/dev/nvidia0`) into the container.
4.  **Device Plugin**:
    *   *Role*: Advertises capacity to K8s Scheduler. "I have 4 GPUs".
    *   *Action*: When a Pod requests `nvidia.com/gpu: 1`, this plugin assigns a specific UUID.
5.  **DCGM Exporter (Data Center GPU Manager)**:
    *   *Role*: Metrics.
    *   *Output*: Prometheus metrics (`DCGM_FI_DEV_GPU_TEMP`, `DCGM_FI_DEV_GPU_UTIL`).

## 2. Multi-Instance GPU (MIG)
*   **Concept**: Split one big GPU (A100) into 7 smaller instances.
*   **Why**: A single inference request does not need 80GB VRAM. Splitting it allows 7 pods to run in parallel with hardware isolation (Memory/Compute).
*   **Configuration**: The Operator can reconfigure the GPU into MIG mode via ConfigMap.

## 3. Time-Slicing (Virtual Sharing)
*   **Concept**: Sharing one GPU among multiple Pods (like CPU threads).
*   **Pros**: Increased density.
*   **Cons**: No memory isolation. If Pod A crashes the GPU memory, Pod B might die. Good for dev/test environments.

## 4. Troubleshooting Guide

### Pod Pending
*   *Cause*: No nodes found with allocatable GPU.
*   *Check*: `kubectl describe node <gpu-node>`. Look for `Allocatable: nvidia.com/gpu: 1`. If 0, the Device Plugin is broken.

### Driver Error
*   *Cause*: Kernel mismatch. The Driver Container failed to compile for the host kernel.
*   *Check*: `kubectl logs -n gpu-operator -l app=nvidia-driver-daemonset`.

### GPU Not Found in Container
*   *Check*: Run `nvidia-smi` inside the pod. If it fails, the RuntimeClass is likely defaulting to `runc` instead of `nvidia`.

## 5. Helm Configuration (Production)
```yaml
# values.yaml
driver:
  enabled: true             # Set false if you pre-install drivers on AMI
  version: "535.129.03"

toolkit:
  enabled: true

devicePlugin:
  enabled: true

dcgmExporter:
  enabled: true
  serviceMonitor:
    enabled: true           # Integrate with Prometheus Operator
```
