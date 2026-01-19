# Core Computer Science Concepts

Notes on the fundamental topics listed in your technical skills.

## 1. Data Structures & Algorithms (DSA)
The foundation of efficient coding and competitive programming (LeetCode).

### Complexity Analysis (Time & Space)
*   **Big O Notation**: Describes how execution time grows with input size ($N$).
*   **O(1)**: Constant (Hash Map lookup).
*   **O(log N)**: Logarithmic (Binary Search).
*   **O(N)**: Linear (Looping through a list).
*   **O(N log N)**: Log-Linear (Efficient sorting like Merge Sort).
*   **O(N^2)**: Quadratic (Nested loops).

### Key Structures
*   **Graph Theory**: BFS (Breadth-First Search) for shortest path, DFS (Depth-First Search) for exploring all paths.
*   **DP (Dynamic Programming)**: Solving complex problems by breaking them into overlapping subproblems and caching results (Memoization).
*   **Trees**: Hierarchical data (Filesystems, DOM).

## 2. Object Oriented Design (OOD)
Structuring code using "Classes" and "Objects".

### The 4 Pillars
1.  **Encapsulation**: Hiding implementation details (Private variables). You interact with an object via its public methods (`car.drive()`), not by rewiring the engine directly.
2.  **Abstraction**: Hiding complexity. You press a button; you don't need to know how the circuit works.
3.  **Inheritance**: Creating new classes from existing ones (`Dog` inherits from `Animal`). Reuse code.
4.  **Polymorphism**: Different classes responding to the same method call (`Dog.speak()` -> "Bark", `Cat.speak()` -> "Meow").

## 3. Distributed Systems
Designing systems that run across multiple computers (scaling).

### CAP Theorem
You can only have 2 of the 3:
*   **Consistency**: Every read receives the most recent write.
*   **Availability**: Every request receives a (non-error) response.
*   **Partition Tolerance**: The system continues to operate despite network messages being dropped.
*   *Reality*: Partitions happen. So you choose between CP (Data is correct, but might timeout) or AP (Always answers, but data might be old).

## 4. operating System (OS)
*   **Process vs Thread**: Process is an execution of a program (Heavy). Thread is a unit of execution within a process (Light, shares memory).
*   **Concurrency vs Parallelism**:
    *   *Concurrency*: Dealing with lot of things at once (Task switching).
    *   *Parallelism*: Doing a lot of things at once (Multi-core).

## 5. Detailed Data Structures Internals

### Hash Maps (Dictionary / Hash Table)
*   **Concept**: Maps keys to values for O(1) average access.
*   **Internals**:
    *   **Hash Function**: Converts key to an integer index.
    *   **Collisions**: When two keys hash to the same index.
        *   *Chaining*: Store a linked list at each index.
        *   *Open Addressing*: Probe for the next empty slot (Linear/Quadratic theories).
*   **Load Factor**: `Entries / Buckets`. Resizing (rehashing) happens when this threshold (e.g., 0.75) is crossed.

## 6. Advanced Operating Systems Details

### Memory Management
*   **Virtual Memory**: Illusion of large memory. Maps virtual addresses to physical RAM using **Page Tables**.
*   **Paging**: Swapping explicit chunks (pages) of memory to disk (Swap space) when RAM is full. Thrashing occurs when CPU spends more time swapping than executing.
*   **Stack vs Heap**:
    *   *Stack*: Local variables, function calls (LIFO). Fast, managed by CPU/Compiler.
    *   *Heap*: Dynamic memory (objects), manually allocated (C++) or GC (Python/Java). Slower, fragmentation risk.

### Concurrency Issues
*   **Deadlock**: Two processes waiting for each other to release resources.
    *   *Conditions*: Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait.
*   **Race Condition**: Outcome depends on the timing/ordering of threads. Prevent with Locks/Mutexes.

## 7. Database Internals

### ACID Properties (Transactions)
*   **Atomicity**: All or nothing. If one part fails, the whole transaction rolls back.
*   **Consistency**: DB remains in a valid state (constraints satisfied).
*   **Isolation**: Transactions don't interfere with each other (Read Committed, Serializable).
*   **Durability**: Committed data is saved (disk) even if power fails (Write-Ahead Logging).

### Indexing
*   **B-Trees / B+ Trees**: Balanced tree structure optimized for disk I/O. Used in most SQL DBs.
    *   *Why?*: Minimizes disk seeks. specific nodes contain ranges of keys.
*   **LSM Trees (Log-Structured Merge-Tree)**: Optimized for write-heavy workloads (Cassandra, RocksDB). Writes to memory buffer, then flushes immutable sorted files to disk.
