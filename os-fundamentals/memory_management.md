# Memory Management (Deep Dive: Paging & TLB)

The illusion of infinite memory.

## 1. Virtual to Physical Translation
*   **Virtual Address**: `0x12345678` (Used by code).
*   **Physical Address**: `0x0000AAB0` (Actual RAM Stick).
*   **MMU (Memory Management Unit)**: Hardware in CPU that translates every single memory access.

### The Page Table (Multi-Level)
*   If we mapped every byte, the map would be huge.
*   We map 4KB **Pages**.
*   **Multi-Level**:
    *   Level 1: Directory (1024 entries) -> Level 2: Table (1024 entries).
    *   Benefits: Sparse tables. If a process uses 1MB, we don't allocated table space for the empty 3GB.

### TLB (Translation Lookaside Buffer)
*   **Problem**: Walking the page table in RAM takes 100 cycles. Doing this for every variable access is too slow.
*   **Solution**: A tiny, ultra-fast cache inside the CPU.
*   **Logic**:
    1.  Check TLB. "Do we know Page 5?"
    2.  **Hit**: Return Physical Frame immediately (1 cycle).
    3.  **Miss**: Walk Page Table in RAM (100 cycles). Add to TLB. Retry.
*   **Context Switch Cost**: Switching processes flushes the TLB (because Mapping changes). This causes a storm of TLB Misses.

## 2. Swapping (Thrashing)
*   When RAM is full, OS moves "Cold" pages to Disk (Swap Space).
*   **Thrashing**:
    1.  Process A runs -> Page Fault (Get A from disk) -> Kick B to disk.
    2.  Process Switch to B.
    3.  Process B runs -> Page Fault (Get B from disk) -> Kick A to disk.
    4.  Disk I/O goes to 100%. CPU utilization drops (waiting for I/O). System freezes.
*   **Solution**: Buy RAM or kill processes.

## 3. Stack vs Heap (Detailed)

| | Stack | Heap (Dynamic) |
| :--- | :--- | :--- |
| **Growth** | Downwards (High -> Low Addr) | Upwards (Low -> High Addr) |
| **Allocation** | Move Pointer (1 instruction) | Find free block, split it, return ptr (Complex) |
| **Fragmentation** | None | Internal & External Fragmentation |
| **Safety** | Thread-Local (Safe) | Shared (Race Conditions) |

## Glossary

*   **Fragmentation**: The inefficiency in memory use. **Internal**: Allocated block is bigger than needed (wasted space inside). **External**: Free memory exists but is split into tiny non-contiguous blocks (cannot fit a large object).
*   **Heap**: A region of memory for dynamic allocation (e.g., `malloc`, `new`). Objects here live until manually freed or garbage collected.
*   **MMU (Memory Management Unit)**: A hardware component in the CPU that translates Virtual Addresses to Physical Addresses at runtime.
*   **Page**: A fixed-length contiguous block of virtual memory (usually 4KB). It is the smallest unit of data for memory management.
*   **Page Fault**: An interrupt that occurs when a program accesses a page that is mapped in the address space but not currently loaded in physical RAM.
*   **Stack**: A region of memory that stores temporary variables created by each function (including `main()`). It operates in a LIFO (Last In First Out) manner.
*   **Thrashing**: A state where the OS spends more time swapping pages in/out of disk than executing actual code, causing the system to freeze.
*   **TLB (Translation Lookaside Buffer)**: A CPU cache that stores recent Virtual-to-Physical address translations to speed up memory access.
