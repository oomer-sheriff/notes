# Backend Development Glossary

A dictionary of terms used in the Backend, API, and System Design guides.

## Database & Data
*   **ACID**: Atomicity, Consistency, Isolation, Durability. A set of properties that guarantee database transactions are processed reliably.
*   **CAP Theorem**: States that a distributed data store can only provide two of the three guarantees: Consistency, Availability, and Partition Tolerance.
*   **Dirty Read**: Reading data that has been written by another transaction but not yet committed.
*   **Polyglot Persistence**: Using multiple data storage technologies (e.g., SQL for transactions, NoSQL for documents) within a single system.
*   **Shard**: A single instance of a database that holds a subset of the total data, used in horizontal scaling.
*   **Trace ID**: A unique identifier assigned to a request at the ingress point, propagated through all microservices to track the entire request lifecycle.
*   **Two-Phase Commit (2PC)**: A standardized protocol for coordinating a distributed transaction across multiple databases to ensure atomicity.

## Architecture
*   **Bulkhead Pattern**: An architecture pattern that isolates resources (like thread pools) so that a failure in one part of the system doesn't bring down the whole application.
*   **Circuit Breaker**: A resilience pattern that stops calling a failing service after a threshold is reached, preventing cascading failures and allowing recovery time.
*   **Cold Start**: The latency experienced when a Serverless function is invoked after being idle, as the provider initiates a new container environment.
*   **Microservices**: An architectural style where an application is composed of small, independent services that communicate over a network (HTTP/gRPC).
*   **Monolith**: A traditional architecture where the entire application is built as a single, unified unit.
*   **Serverless (FaaS)**: A cloud computing model where the cloud provider manages the infrastructure, and developers just deploy code (functions) that runs in response to events.

## Caching & Performance
*   **Bloom Filter**: A space-efficient probabilistic data structure that tests whether an element is a member of a set. It yields "possibly in set" or "definitely not in set".
*   **Cache-Aside (Lazy Loading)**: A strategy where the application manages the cache. It checks the cache first; if empty, it queries the DB and populates the cache.
*   **Cache Penetration**: A situation where requests for data that doesn't exist (e.g., id=-1) pass through the cache and hit the database, often used in attacks.
*   **Consistent Hashing**: A distributed hashing scheme used in caching clusters where adding or removing a node only requires re-mapping a small fraction of keys.
*   **Rate Limiting**: Controlling the rate of traffic sent or received by a network interface controller to prevent DoS attacks or overuse.
*   **Thundering Herd**: A race condition where many processes wake up simultaneously to update the same expired cache key, causing a spike in database load.
*   **Token Bucket**: A rate-limiting algorithm that allows short bursts of traffic by "accumulating" permission tokens over time.
*   **Write-Behind (Write-Back)**: A strategy where data is written to the cache first and acknowledged immediately, then asynchronously synced to the database.
*   **Write-Through**: A strategy where data is written to both the cache and the database simultaneously.

## Python Internals
*   **ASGI**: Asynchronous Server Gateway Interface. Standard for Python async web servers.
*   **Event Loop**: The core execution model of asynchronous programming (like `asyncio`) that manages non-blocking I/O.
*   **GIL (Global Interpreter Lock)**: The mutex in CPython that prevents multiple native threads from executing Python bytecodes simultaneously.
*   **WSGI**: Web Server Gateway Interface. Legacy standard for blocking Python web applications.
