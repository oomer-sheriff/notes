# RabbitMQ Guide (Deep Dive & High Availability)

RabbitMQ is a message broker that implements AMQP (Advanced Message Queuing Protocol). It is "Smart Broker, Dumb Consumer".

## 1. Exchange Patterns (Routing Logic)

*   **Direct Exchange**: Exact Match. Key `error` -> Queue `error_log`.
*   **Fanout Exchange**: Broadcast. Key `anything` -> Queue A, Queue B, Queue C.
*   **Topic Exchange**: Wildcards. Key `user.login.usa` matches `user.*.usa`.
*   **Headers Exchange**: Routes based on Header attributes.

## 2. High Availability (HA) & Clustering

### Mirrored Queues (Classic HA)
*   **Concept**: A queue is hosted on Node A, and mirrored (copied) to Node B.
*   **Failure**: If Node A dies, Node B takes over.
*   **Performance**: Synchronization is slow. (Deprecated in 3.12+).

### Quorum Queues (Modern HA)
*   **Algorithm**: Based on **Raft Consensus** (like etcd/Kafka).
*   **Durability**: Data is safe as long as N/2 + 1 nodes are alive.
*   **Use Case**: Mission-critical data (Payments).

## 3. Reliability Patterns

### Dead Letter Exchange (DLX)
*   **Scenario**: A consumer fails to process a message 5 times.
*   **Action**: Instead of discarding it, RabbitMQ moves it to a `dead-letter-queue`.
*   **Recovery**: Admins inspect the DLQ later to replay messages.

### Lazy Queues
*   **Scenario**: RAM is expensive.
*   **Lazy Queue**: Writes messages directly to Disk (not RAM).
*   **Benefit**: Can store millions of messages with low RAM usage. Good for "Backlog" scenarios where consumers are offline.

## 4. RabbitMQ vs Kafka (The Showdown)

| Feature | RabbitMQ | Kafka |
| :--- | :--- | :--- |
| **Model** | Smart Broker (Push). | Dumb Broker (Pull). |
| **Storage** | Queue (Removed after read). | Log (Retained for 7 days). |
| **Throughput** | 20k - 50k msgs/sec. | 1 Million+ msgs/sec. |
| **Routing** | Complex (Wildcards, Bindings). | Simple (Topic Partition). |
| **Use Case** | Complex routing (Emails, Tasks). | Streaming, Event Sourcing. |
