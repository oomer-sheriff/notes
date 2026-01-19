# Processes & Threads (Deep Dive: Scheduler Internals)

How Linux decides who runs next.

## 1. The Linux Scheduler (CFS)
The **Completely Fair Scheduler (CFS)** is the default algorithm since kernel 2.6.23.

### The Concept
*   **Ideal World**: If you have 2 tasks and 50ms, each gets 25ms perfectly.
*   **Virtual Runtime (`vruntime`)**: The metrics CFS tracks.
    *   `vruntime` increases as a task runs.
    *   Tasks with lower `vruntime` are "starving" and deserve to run next.
*   **Red-Black Tree**: The data structure storing all runnable tasks.
    *   Sorted by `vruntime`.
    *   Left-most node = Process with lowest `vruntime`. (Next to run).
    *   Insertion/Deletion is O(log N).

### Niceness & Weight
*   **Nice Value**: -20 (High Prio) to +19 (Low Prio).
*   **Weight**: Process with high priority gains `vruntime` *slower* than others (so it gets to stay on the CPU longer before the OS thinks "You've had enough").

## 2. Context Switching Internals
Switching from Process A to Process B involves:
1.  **User -> Kernel**: Syscall or Interrupt.
2.  **Save Registers**: Store Program Counter (PC), Stack Pointer (SP) of Process A in its PCB.
3.  **Scheduler**: Pick Process B.
4.  **TLB Flush** (Process Switch Only): The Translation Lookaside Buffer (Memory Cache) is cleared because Process B has different Virtual Memory mappings. **This makes Process switches expensive**.
5.  **Restore Registers**: Load B's PC and SP.
6.  **Kernel -> User**: Resume B.

## 3. Thread Models
*   **User-Level Threads (Green Threads)**: Managed by language runtime (Go Goroutines, Python AsyncIO). OS sees 1 Process.
    *   *Pros*: Fast switching (No kernel involvement).
    *   *Cons*: If one thread blocks on I/O, the whole process blocks (OS thinks the process is waiting).
*   **Kernel-Level Threads**: OS manages thread. (Java Threads, Python `threading`).
    *   *Pros*: OS can schedule threads on different CPU cores (Parallelism).
    *   *Cons*: Heavier context switch.

## 4. Copy-on-Write (fork)
When `fork()` is called to create a child process:
*   Linux does **NOT** copy all memory.
*   It points Child's virtual memory to Parent's physical memory pages, marked **Read-Only**.
*   If Child tries to **Write**, CPU raises exception -> Kernel pauses -> Copies *only that specific page* -> Marks it Read-Write -> Resumes.
*   *Benefit*: Spawning processes is super fast.
