# System Design Principles

Concepts for designing scalable distributed systems.

## 1. CAP Theorem
In a distributed data store, you can only pick 2 of 3:
*   **Consistency (C)**: Every read receives the most recent write.
*   **Availability (A)**: Every request receives a response (no errors).
*   **Partition Tolerance (P)**: The system works even if the network drops messages.

*   **P is Mandatory**: Networks fail. So you choose CP or AP.
    *   **CP (MongoDB, Redis)**: If network splits, reject writes to prevent data divergence.
    *   **AP (Cassandra, DynamoDB)**: If network splits, accept writes on both sides. Resolve conflicts later (Eventual Consistency).

## 2. Load Balancing Concepts

### Algorithms
*   **Round Robin**: Request 1 -> Server A, Request 2 -> Server B. (Simple).
*   **Least Connections**: Send to the server with fewest active connections. (Smart).
*   **IP Hash**: User IP `1.2.3.4` always goes to Server A. (Useful for Sticky Sessions).

### Consistent Hashing
Used in Distributed Caches (like Memcached clusters).
*   **Problem**: `Hash(key) % N_Servers`. If you add 1 server, N changes. Keys remap to wrong servers. Cache is flushed.
*   **Solution**: Consistent Hashing maps servers and keys to a "Ring". Adding a server only moves keys from its immediate neighbor. Minimizes data movement.

## 3. Rate Limiting
Preventing abuse.

### Algorithms
*   **Token Bucket**: User receives 5 tokens/sec. Processing takes a token. Allows "bursts" (can use bank up tokens).
*   **Leaky Bucket**: Requests enter a queue and are processed at a constant rate. Smooths out traffic.
*   **Fixed Window**: "100 requests per minute". (Flaw: Can send 100 at 11:59:59 and 100 at 12:00:01).
*   **Sliding Window Log**: Stores timestamps. Accurate but expensive (RAM).

## 4. Resilience
*   **Circuit Breaker**: If "Payment Service" fails 5 times, stop calling it. Return error immediately. retry after 1 min. prevents cascading failure.
*   **Bulkhead Pattern**: Partition resources (thread pools). If "Image Upload" uses all threads, "Login" should have its own pool so it keeps working.

## Glossary

*   **Bulkhead Pattern**: An architecture pattern that isolates resources (like thread pools) so that a failure in one part of the system doesn't bring down the whole application.
*   **Circuit Breaker**: A resilience pattern that stops calling a failing service after a threshold is reached, preventing cascading failures and allowing recovery time.
*   **Consistent Hashing**: A distributed hashing scheme where adding or removing a node (server) only requires re-mapping a small fraction of keys, minimizing cache thrashing.
*   **Rate Limiting**: Controlling the rate of traffic sent or received by a network interface controller to prevent DoS attacks or overuse.
*   **Token Bucket**: A rate-limiting algorithm that allows short bursts of traffic by "accumulating" permission tokens over time.
