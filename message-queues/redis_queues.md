# Redis Queues & Pub/Sub

Redis is primarily an in-memory key-value store, but its speed and data structures make it an excellent lightweight message broker.

## Two Modes

### 1. Redis Pub/Sub (Fire and Forget)
*   **Mechanism**: Publishers send to a channel. Subscribers listen.
*   **Ephemereal**: If no one is listening when a message is sent, the message is **lost**.
*   **Use Case**: Real-time chat, Notifications, Live Scoreboard.

### 2. Redis Lists (Work Queue)
*   **Mechanism**: Use `LPUSH` (Left Push) to add to a list, and `BRPOP` (Blocking Right Pop) to remove.
*   **Persistent**: Messages stay in the list until someone pops them.
*   **Use Case**: Simple background jobs (this is what Celery uses by default).

## Python Implementation
Library: `redis` (`pip install redis`)

### Pub/Sub Example

**Subscriber:**
```python
import redis

client = redis.Redis(host='localhost', port=6379)
pubsub = client.pubsub()

pubsub.subscribe('sports-news')

print("Listening for news...")
for message in pubsub.listen():
    if message['type'] == 'message':
        print(f"Breaking News: {message['data'].decode('utf-8')}")
```

**Publisher:**
```python
import redis

client = redis.Redis(host='localhost', port=6379)

client.publish('sports-news', 'Team A won the match!')
```

### List Queue Example (Producer)

```python
import redis

client = redis.Redis()

# Add jobs to the queue
client.lpush('job-queue', 'resize_image_1.jpg')
client.lpush('job-queue', 'resize_image_2.jpg')
```

### List Queue Example (Consumer)

```python
import redis

client = redis.Redis()

print("Waiting for jobs...")
while True:
    # 0 means wait forever until a job arrives
    queue, job = client.brpop('job-queue', 0)
    print(f"Processing: {job.decode('utf-8')}")
```

## When to use Redis?
*   **Speed**: It is incredibly fast (RAM-based).
*   **Simplicity**: No need to set up a heavy broker like Kafka or RabbitMQ if you already use Redis for caching.
*   **Short-lived Data**: Best when you don't need strictly durable guarantees (though Redis *can* persist to disk, it's not its primary strength compared to Kafka).
