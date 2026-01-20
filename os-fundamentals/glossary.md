# OS Fundamentals Glossary

A dictionary of terms used in the Operating System guides.

## Processes & Concurrency
*   **Atomic Operation**: An operation that completes in a single step relative to other threads. It cannot be interrupted or seen in an intermediate state.
*   **CFS (Completely Fair Scheduler)**: The default Linux process scheduler. It aims to allocate CPU time to tasks fairly using a "virtual runtime" metric.
*   **Context Switch**: The process of storing the state of a CPU (registers, PC) so that it can be restored later, allowing multiple processes to share a single CPU.
*   **Copy-on-Write (CoW)**: An optimization where the OS delays copying memory during a `fork()` until a write occurs. Both parent and child share the same physical pages initially.
*   **Critical Section**: A block of code that accesses shared resources and must not be executed by more than one thread at a time.
*   **Deadlock**: A situation where two or more threads are blocked forever, each waiting for the other to release a resource.
*   **Green Threads**: User-space threads managed by a runtime (like Go) rather than the OS kernel. They are lighter but cannot run in parallel on multiple cores unless the runtime schedules them onto multiple OS threads.
*   **Mutex (Mutual Exclusion)**: A locking mechanism that ensures only one thread can execute a critical section at a time.
*   **PCB (Process Control Block)**: A data structure in the OS kernel that stores all information about a specific process (PID, state, registers, memory pointers).
*   **Race Condition**: A bug that occurs when the output of a program depends on the unpredictable timing (ordering) of threads or processes.
*   **Red-Black Tree**: A self-balancing binary search tree used by the CFS to store runnable tasks sorted by `vruntime` for O(log N) insertion and deletion.
*   **Semaphore**: A synchronization primitive that maintains a count of available resources, allowing a specific number of threads to access them simultaneously.
*   **vruntime**: Virtual Runtime. A counter that tracks how much time a task has spent running on the CPU, weighted by its priority (nice value).

## Memory Management
*   **Fragmentation**: The inefficiency in memory use. **Internal**: Allocated block is bigger than needed (wasted space inside). **External**: Free memory exists but is split into tiny non-contiguous blocks (cannot fit a large object).
*   **Heap**: A region of memory for dynamic allocation (e.g., `malloc`, `new`). Objects here live until manually freed or garbage collected.
*   **MMU (Memory Management Unit)**: A hardware component in the CPU that translates Virtual Addresses to Physical Addresses at runtime.
*   **Page**: A fixed-length contiguous block of virtual memory (usually 4KB). It is the smallest unit of data for memory management.
*   **Page Fault**: An interrupt that occurs when a program accesses a page that is mapped in the address space but not currently loaded in physical RAM.
*   **Stack**: A region of memory that stores temporary variables created by each function (including `main()`). It operates in a LIFO (Last In First Out) manner.
*   **Thrashing**: A state where the OS spends more time swapping pages in/out of disk than executing actual code, causing the system to freeze.
*   **TLB (Translation Lookaside Buffer)**: A CPU cache that stores recent Virtual-to-Physical address translations to speed up memory access.

## File Systems
*   **Direct I/O**: A method of reading/writing where the application bypasses the OS Page Cache and talks directly to the disk controller. Used by Databases for data integrity.
*   **Hard Link**: A directory entry that points to an existing Inode. If the original filename is deleted, the data persists as long as one Hard Link exists.
*   **Inode (Index Node)**: A data structure on a filesystem that stores metadata about a file (permissions, owner, size, disk block locations) but not its name.
*   **Journaling**: A crash-recovery mechanism where the filesystem logs intended changes (the journal) before making them, ensuring consistency after a power failure.
*   **Page Cache**: A section of RAM used by the OS to store copies of data read from disk, speeding up future access.
*   **Soft Link (Symbolic Link)**: A special file that contains a reference (path) to another file or directory. If the target is deleted, the link becomes broken.
