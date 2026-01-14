# Apache Kafka Guide

Kafka is a distributed **Example Streaming Platform**. Unlike RabbitMQ (which acts like a post office), Kafka acts like a **Log Book**.

## Core Concepts

### 1. The Log (Topic)
In Kafka, messages are not "popped" and deleted. They are appended to the end of a log (Topic).
*   **Immutable**: Once written, a record cannot be changed.
*   **Retention**: Messages stay for X days (e.g., 7 days) even after being read.

### 2. Partitions
A Topic is split into **Partitions** (e.g., Partition 0, 1, 2) which are spread across different servers. This allows massive parallel scaling.

### 3. Consumer Groups (The "Killer Feature")
Scaling reads is automatic.
*   If you have a Topic with 3 Partitions.
*   And you start a "Consumer Group" with 3 instances.
*   Kafka automatically assigns 1 partition to each instance.
*   If one crashes, Kafka rebalances the load to the other two.

## Python Implementation
Library: `kafka-python` (`pip install kafka-python`)

### 1. Producer
```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

# Send message to 'user-logins' topic
producer.send('user-logins', {'user_id': 123, 'action': 'login'})
producer.flush()
print("Sent message")
```

### 2. Consumer
```python
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'user-logins',
    bootstrap_servers=['localhost:9092'],
    auto_offset_reset='earliest', # Start from beginning if no history
    enable_auto_commit=True,
    group_id='analytics-group',   # Important: Defines the consumer group
    value_deserializer=lambda x: json.loads(x.decode('utf-8'))
)

for message in consumer:
    print(f"Partition: {message.partition}, Offset: {message.offset}")
    print(f"Value: {message.value}")
```

## Comparisons: Kafka vs RabbitMQ

| Feature | RabbitMQ | Kafka |
| :--- | :--- | :--- |
| **Model** | Smart Broker, Dumb Consumer. | Dumb Broker, Smart Consumer. |
| **Message Life** | Deleted upon Ack. | Persisted for days/years. |
| **Throughput** | High (Thousands/sec). | Extreme (Millions/sec). |
| **Replay** | No. | Yes, you can re-read old messages. |
| **Best For** | Complex routing, Task queues. | Event sourcing, Activity tracking, heavy data pipelines. |
