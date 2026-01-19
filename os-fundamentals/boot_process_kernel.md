# Boot Process & The Kernel

How the computer wakes up.

## 1. The Boot Chain
1.  **BIOS/UEFI**: Motherboard firmware checks hardware (POST). Finds the Bootloader.
2.  **Bootloader (GRUB)**: Loads the Kernel into RAM.
3.  **Kernel**: Mounts the Root Filesystem. Detects hardware drivers. Starts `init`.
4.  **Init (Systemd)**: Implementing PID 1. Starts all background services (Networking, GUI, Docker).

## 2. Kernel Space vs User Space
The CPU has rings of privilege.
*   **Kernel Space (Ring 0)**: Full Access to Hardware (RAM, Disk, Network Card). If code crashes here, the whole computer halts (Blue Screen / Kernel Panic).
*   **User Space (Ring 3)**: Restricted. Where your Browser, Python, Games run. If code crashes here, only that program dies.

## 3. System Calls (The Bridge)
How User Space talks to Kernel Space.
*   Your Python code cannot "Write to Disk". It asks the Kernel to do it.
*   **User**: `f.write("hello")` -> **Libc** -> `write()` Syscall -> **Context Switch** -> **Kernel**: Writes to disk -> returns result.
*   **Examples**: `open`, `read`, `fork`, `exec`, `kill`.
*   **Cost**: Syscalls are expensive (Context Switch). Efficient code minimizes them (e.g., using Buffering).
