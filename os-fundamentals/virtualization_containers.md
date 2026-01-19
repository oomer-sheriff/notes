# Virtualization & Containers (Internals)

How Docker actually works. It's not magic; it's Linux features.

## 1. Virtual Machines (VMs)
*   **Hypervisor (Type 1 or 2)**: Emulates hardware (Virtual CPU, Virtual RAM).
*   **Structure**: Hardware -> Hypervisor -> **Guest OS** -> App.
*   **Pros**: Total Isolation (Different Kernels). Windows on Linux.
*   **Cons**: Heavy (GBs of RAM). Slow boot (Minutes).

## 2. Containers (Docker)
*   **Concept**: Process Isolation. No Virtual Hardware. No Guest OS.
*   **Structure**: Hardware -> Host Kernel -> **Container Engine** -> App.
*   **Shared Kernel**: All containers share the *same* Linux Kernel as the host. (That's why you can't run a native Windows container on Linux directly).

## 3. The Secret Sauce (Linux Namespaces & Cgroups)
Docker is just a wrapper around these two Kernel features.

### Namespaces (Isolation)
"What can I see?"
*   **PID Namespace**: Process thinks it is PID 1. Can't see other processes on the host.
*   **Net Namespace**: Process has its own IP, localhost, and ports.
*   **Mnt Namespace**: Process has its own Filesystem (`/`).

### Cgroups (Control Groups - Limitation)
"How much can I use?"
*   **Memory**: Limit container to 512MB RAM. OOM Kill it if it exceeds.
*   **CPU**: Limit container to 0.5 CPU cores.

## 4. Union Filesystem (OverlayFS)
Why is `docker build` so fast?
*   **Layers**: Image is built in read-only layers.
*   **Copy-on-Write (CoW)**: When a container starts, it adds a thin "Write Layer" on top. If you edit a file, it copies it up to the write layer. The underlying image remains unchanged.
