# Kafka Guide (Deep Dive & Internals)

Apache Kafka is a distributed event streaming platform. It is a **Log**, not a traditional Queue.

## 1. Internals: Anatomy of a Topic

### Partitions (The Unit of Scale)
*   A Topic is split into N Partitions (`P0, P1, P2`).
*   **Ordering**: Order is guaranteed *only within a partition*.
*   **Offset**: The unique ID of a message in a partition. It never resets. Consumers store their "Current Offset" to know what they have read.

### Replication Factor (RF)
*   `RF=3`: Each partition has 1 Leader and 2 Followers.
*   **Leader**: Handles all Reads/Writes.
*   **Follower**: Passively copies data from Leader. If Leader dies, a Follower is elected Leader.

## 2. Consumer Groups & Rebalancing

### The Consumer Group Protocol
*   **Rule**: One partition can be consumed by ONLY ONE consumer in a group at a time.
    *   If you have 10 partitions and 5 consumers, each gets 2.
    *   If you have 10 partitions and 20 consumers, 10 consumers are **Idle**.
*   **Rebalancing**:
    *   What happens if a Consumer crashes? The Group Coordinator (Broker) detects it.
    *   It triggers a "Rebalance". Use `IncrementalCooperativeRebalance` strategy to avoid "Stop-the-world" pauses.

## 3. Delivery Semantics (The Guarantee)

| Semantics | Mechanism | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **At-Most-Once** | Commit offset *before* processing. | Fastest. | Data Loss if crash during processing. |
| **At-Least-Once** | Commit offset *after* processing. (Standard). | Safe. | Duplicates if crash after processing but before commit. |
| **Exactly-Once** | Transactions (Kafka Streams). | Perfect. | Slower. Complex. |

## 4. Python Example (kafka-python)

```python
from kafka import KafkaProducer

# 1. Producer (Optimized)
producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    acks='all',        # Wait for all replicas (Durability)
    retries=3,         # Retry on failure
    batch_size=16384,  # Batch messages (Throughput)
    linger_ms=5        # Wait 5ms to fill batch
)

producer.send('my-topic', key=b'user_1', value=b'login')
producer.flush()
```
