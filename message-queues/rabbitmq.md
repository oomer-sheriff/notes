# RabbitMQ Guide

RabbitMQ is the most popular open-source "traditional" message broker. It implements the Advanced Message Queuing Protocol (AMQP).

## Core Concepts: The Exchange
Unlike simple queues, RabbitMQ introduces a powerful routing component called the **Exchange**.
*   Producers send messages to an **Exchange**.
*   The Exchange pushes them to **Queues** based on rules (Bindings).
*   Consumers read from Queues.

### Exchange Types
1.  **Direct**: Match exact "Routing Key" (e.g., `error` goes to ErrorQueue).
2.  **Topic**: Match pattern (e.g., `audit.*` matches `audit.login` and `audit.upload`).
3.  **Fanout**: Broadcast to ALL queues (Pub/Sub).
4.  **Headers**: Match message headers (rarely used).

## Python Implementation
Library: `pika` (`pip install pika`)

### 1. Producer (Sender)
```python
import pika

# Connect
connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

# Create Queue (idempotent)
channel.queue_declare(queue='hello')

# Send Message
channel.basic_publish(exchange='',
                      routing_key='hello',
                      body='Hello World!')
print(" [x] Sent 'Hello World!'")

connection.close()
```

### 2. Consumer (Receiver)
```python
import pika, sys, os

def main():
    connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
    channel = connection.channel()

    channel.queue_declare(queue='hello')

    def callback(ch, method, properties, body):
        print(f" [x] Received {body}")
        # Manual Acknowledgment (Important!)
        ch.basic_ack(delivery_tag=method.delivery_tag)

    # Listen
    channel.basic_consume(queue='hello', on_message_callback=callback)

    print(' [*] Waiting for messages. To exit press CTRL+C')
    channel.start_consuming()

if __name__ == '__main__':
    try:
        main()
    except KeyboardInterrupt:
        sys.exit(0)
```

## When to use RabbitMQ?
*   **Complex Routing**: You need A/B routing, or specific messages going to specific workers.
*   **Reliability**: It supports ACKs, durable messages, and guarantees delivery better than lightweight solutions.
*   **Task Queues**: standard choice for background job processing (used by Celery).
