# Advanced Database Design & Scaling (Deep Dive)

How to handle success (Scaling from 1 to 1 Million QPS).

## 1. Sharding (Horizontal Scaling)
Splitting a large database across multiple servers.

### Strategies
*   **Key-Based (Hash)**: `ShardID = Hash(UserID) % TotalShards`.
    *   *Pros*: Even distribution.
    *   *Cons*: **Re-sharding** is painful. If you go from 10 to 11 servers, nearly ALL keys move.
*   **Range-Based**: `IDs 1-100K` -> Shard A. `100K-200K` -> Shard B.
    *   *Pros*: Easy range queries.
    *   *Cons*: **Hotspots**. If IDs are timestamps, the newest shard takes 100% of write traffic.
*   **Directory-Based**: a Lookup Table service says "User 5 is on Shard 8".
    *   *Pros*: Flexible.
    *   *Cons*: Single point of failure (The Lookup Service).

### Challenges
*   **Cross-Shard Joins**: You can't join `Orders` (Shard A) and `Users` (Shard B). You must do it in the Application Code.
*   **Distributed Transactions**: Maintaining ACID across shards requires **Two-Phase Commit (2PC)**, which is very slow.

## 2. Distributed Tracing (Observability)
In a microservices world, one request hits 5 services. If it's slow, *who* is slow?

*   **Trace ID**: A UUID generated at the Edge (Load Balancer/Gateway).
*   **Span ID**: Each step (Service A calling Service B, Service B calling DB) generates a Span linked to the Trace ID.
*   **Propagation**: The Trace ID is passed in HTTP Headers (`X-B3-TraceId`) or gRPC Metadata.
*   **Tools**: Jaeger, Zipkin, OpenTelemetry.

## 3. CAP Theorem (The Trade-offs)
You can only have 2 of 3: **Consistency**, **Availability**, **Partition Tolerance**.

*   **Scenario**: Network Cable between Data Center A and B is cut (Partition).
*   **CP (Consistency + Partition)**:
    *   You write to Data Center A. It CANNOT talk to B.
    *   System returns **Error** or waits.
    *   *Use Case*: Banks (Cannot allow ATM to withdraw if balance isn't synced).
*   **AP (Availability + Partition)**:
    *   You write to Data Center A. It accepts it.
    *   User in Data Center B sees old data.
    *   *Use Case*: Social Media (Better to show an old timeline than an error page).

## 4. Isolation Levels (ACID Deep Dive)
How "isolated" are your transactions?

| Level | Phenomenon Prevented | Speed |
| :--- | :--- | :--- |
| **Read Uncommitted** | Nothing. (Dirty Reads). | Fast. |
| **Read Committed** | Dirty Reads. (Default in Postgres). | Medium. |
| **Repeatable Read** | Non-repeatable Reads. | Slow. |
| **Serializable** | Phantom Reads. (Perfect isolation). | Slowest (Locks everything). |

## Glossary

*   **ACID**: Atomicity, Consistency, Isolation, Durability. A set of properties that guarantee database transactions are processed reliably.
*   **CAP Theorem**: States that a distributed data store can only provide two of the three guarantees: Consistency, Availability, and Partition Tolerance.
*   **Dirty Read**: Reading data that has been written by another transaction but not yet committed.
*   **Phantom Read**: A phenomenon where a query returns a different set of rows when re-executed within the same transaction because another transaction inserted/deleted rows.
*   **Sharding**: A method of horizontal scaling that splits a large dataset across multiple database instances (shards) based on a key (e.g., User ID).
*   **Trace ID**: A unique identifier assigned to a request at the ingress point, propagated through all microservices to track the entire request lifecycle.
*   **Two-Phase Commit (2PC)**: A standardized protocol for coordinating a distributed transaction across multiple databases to ensure atomicity.
