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
