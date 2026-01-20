# Concurrency & Synchronization

When multiple threads try to touch the same data, bad things happen.

## 1. The Race Condition
*   **Scenario**:
    1.  Thread A reads `count` (5).
    2.  Thread B reads `count` (5).
    3.  Thread A adds 1 and writes `6`.
    4.  Thread B adds 1 and writes `6`.
*   **Result**: Count should be 7, but is 6. Data is corrupted.

## 2. Locks (Mutex)
**Mut**ual **Ex**clusion.
*   **Concept**: Only one thread can hold the "Key" (Lock) at a time.
*   **Usage**:
    ```python
    lock.acquire()
    count += 1  # Critical Section
    lock.release()
    ```
*   **Downside**: Slows down the system (threads must wait).

## 3. Deadlock
The ultimate freeze.
*   **Scenario**:
    *   Thread A holds Lock 1, waits for Lock 2.
    *   Thread B holds Lock 2, waits for Lock 1.
*   **Result**: Both wait forever.
*   **Dining Philosophers Problem**: 5 philosophers, 5 forks. If everyone picks up the left fork, no one can eat.

## 4. Semaphores
A generic lock that allows *N* users.
*   **Binary Semaphore**: Same as a Mutex (Open/Closed).
*   **Counting Semaphore**: "Only 5 threads allowed in the database at once". (Like a bouncer with a clicker).

## 5. Atomic Operations
Hardware instructions that cannot be interrupted.
*   `AtomicIncrement`: Adds 1 in a single CPU cycle. No lock needed. Extremely fast (used in Redis).

## Glossary

*   **Atomic Operation**: An operation that completes in a single step relative to other threads. It cannot be interrupted or seen in an intermediate state.
*   **Critical Section**: A block of code that accesses shared resources and must not be executed by more than one thread at a time.
*   **Deadlock**: A situation where two or more threads are blocked forever, each waiting for the other to release a resource.
*   **Mutex (Mutual Exclusion)**: A locking mechanism that ensures only one thread can execute a critical section at a time.
*   **Race Condition**: A bug that occurs when the output of a program depends on the unpredictable timing (ordering) of threads or processes.
*   **Semaphore**: A synchronization primitive that maintains a count of available resources, allowing a specific number of threads to access them simultaneously.
