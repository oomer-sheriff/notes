# Python Backend Internals

Understanding how Python servers actually work.

## 1. WSGI vs ASGI

### WSGI (Web Server Gateway Interface)
*   **Era**: Django, Flask (Classic).
*   **Model**: Synchronous / Blocking.
*   **How**: One Request = One Thread.
*   **Limit**: If you have 4 threads and 4 users are uploading large files, the 5th user waits.
*   **Servers**: Gunicorn, uWSGI.

### ASGI (Asynchronous Server Gateway Interface)
*   **Era**: FastAPI, Django Channels.
*   **Model**: Asynchronous / Non-blocking.
*   **How**: Uses `async/await` (Event Loop). One Thread = Thousands of Requests.
*   **Mechanism**: When a request waits for DB/Network, the CPU switches to handle another request essentially.
*   **Servers**: Uvicorn, Hypercorn.

## 2. The GIL (Global Interpreter Lock)
*   **What**: A mutex that prevents multiple native threads from executing Python bytecodes at once.
*   **Impact**: Python threads are **Concurrency** (Task Switching), not **Parallelism** (Multi-core).
*   **IO-Bound (Web Servers)**: GIL is NOT a problem. Threads wait for Database/Network anyway. Threading works fine.
*   **CPU-Bound (Image Processing)**: GIL IS a problem. You need **Multiprocessing** (separate processes) to use all cores.

## 3. Concurrency Models
*   **Multithreading**: Shared Memory. Lightweight. Good for IO. (Blocked by GIL for CPU).
*   **Multiprocessing**: Separate Memory. Heavy overhead. Bypasses GIL. Good for CPU.
*   **AsyncIO**: Single Thread. Cooperative Multitasking. Zero overhead context switching. Best for high-concurrency web servers (FastAPI).

## 4. Production Setup (Gunicorn + Uvicorn)
Why do we run `gunicorn -k uvicorn.workers.UvicornWorker`?
*   **Uvicorn**: Very fast ASGI worker. Runs the event loop.
*   **Gunicorn**: Process Manager. Spawns multiple Uvicorn *processes* (workers) to use all CPU cores.
*   **Equation**: `Workers = 2 * CPU_Cores + 1`.

## Glossary

*   **ASGI (Asynchronous Server Gateway Interface)**: A standard interface between async-capable Python web servers, frameworks, and applications. Supports WebSockets and HTTP/2.
*   **Event Loop**: The core of asynchronous programming (like in Node.js or Python `asyncio`) that manages and executes non-blocking I/O operations.
*   **GIL (Global Interpreter Lock)**: A mechanism in CPython that prevents multiple native threads from executing Python bytecode simultaneously, limiting CPU-bound parallelism.
*   **Multiprocessing**: A concurrency model that uses separate memory spaces (processes) for each task, effectively bypassing the GIL to utilize multiple CPU cores.
*   **WSGI (Web Server Gateway Interface)**: The legacy standard interface for Python web applications. It is blocking and does not natively support async features.
