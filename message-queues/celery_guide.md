# Celery Guide (Distributed Task Queue)

Celery is not a broker itself. It is a **Distributed Task Queue** system that wraps around a broker (like RabbitMQ or Redis) to make background job processing in Python extremely easy.

## How it fits in
*   **The Code**: Your Python functions decorated with `@app.task`.
*   **The Broker**: RabbitMQ or Redis (stores the pending jobs).
*   **The Worker**: A separate process that pops jobs from the Broker and executes your Code.
*   **The Backend**: Database or Redis (stores the results/return values).

## Why use Celery?
*   **Abstraction**: You don't need to write raw AMQP or Redis commands. You just call python functions interactively.
*   **Features**: Retries, Scheduling (Crontab), Rate Limiting, Prioritization.
*   **Ecosystem**: Integrates perfectly with Django and Flask.

## Python Implementation
Library: `celery` (`pip install celery`)

### 1. Define the App (`tasks.py`)
```python
from celery import Celery

# Setup: Use Redis as both Broker and Result Backend
app = Celery('tasks',
             broker='redis://localhost:6379/0',
             backend='redis://localhost:6379/0')

@app.task
def add(x, y):
    return x + y
```

### 2. Start the Worker (Terminal)
In your terminal, run the worker process:
```bash
celery -A tasks worker --loglevel=info
```

### 3. Call the Task (Python Shell / Web App)
You don't call `add(4, 4)` directly (that would be synchronous). You use `.delay()`:

```python
from tasks import add

# Send task to queue
result = add.delay(4, 4)

print(f"Task ID: {result.id}")

# Check if done (Async)
if result.ready():
    print(f"Result: {result.get()}")
else:
    print("Still processing...")
```

## Advanced Features

### Periodic Tasks (Celery Beat)
Run a task every Monday morning.
```python
app.conf.beat_schedule = {
    'send-weekly-report': {
        'task': 'tasks.send_report',
        'schedule': crontab(hour=7, minute=30, day_of_week=1),
    },
}
```

### Retries
Automatically retry if the external API fails.
```python
@app.task(bind=True, max_retries=3)
def scrape_url(self, url):
    try:
        return requests.get(url)
    except Exception as exc:
        # Retry in 60 seconds
        raise self.retry(exc=exc, countdown=60)
```
