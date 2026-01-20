# Caching Strategies (Deep Dive)

There are only two hard things in Computer Science: cache invalidation and naming things.

## 1. Caching Topology

### In-Memory (Local Cache)
*   **Where**: Inside the Application's RAM (e.g., Python `functools.lru_cache`, Java `HashMap`).
*   **Speed**: Nanoseconds.
*   **Cons**:
    *   **Drift**: Server A has `price=10`. Server B has `price=11`. Inconsistent.
    *   **Memory Limit**: Can't store GBs.
    *   **Cold Start**: Clears on restart.

### Distributed Cache (Remote)
*   **Where**: Redis / Memcached cluster.
*   **Speed**: Milliseconds (Network round-trip).
*   **Pros**: Shared truth for all servers. Persists across app restarts.
*   **Cons**: Network failure risk. Serialization overhead.

## 2. Advanced Patterns

### Cache-Aside (Lazy Loading) - Detailed
1.  **Read**: App -> Cache (Miss) -> DB (Hit) -> Write to Cache -> Return.
2.  **Update**:
    *   **Option A**: Update DB -> Update Cache. (Risk: Race Condition).
    *   **Option B**: Update DB -> **Delete** Cache. (Better. Next read will re-fetch fresh data).

### Write-Through
*   App -> Cache -> DB (Synchronous).
*   **Pros**: Safe. Consistent.
*   **Cons**: Latency of 2 writes.

### Write-Behind (Write-Back)
*   App -> Cache (Ack Success). Background Async -> DB.
*   **Pros**: Extreme Write throughput.
*   **Cons**: **DATA LOSS** if Cache crashes before syncing.

## 3. The Thundering Herd Problem
When a hot key expires, 10,000 requests hit the DB simultaneously.

### Solution 1: Probabilistic Early Expiration (Jitter)
*   TTL is 60 seconds.
*   App logic:
    ```python
    gap = probabilistic_value() # e.g., random number
    if (ttl_remaining - gap) < 0:
        recompute_cache()
    ```
*   Result: One lucky thread refreshes the cache *before* it actually expires.

### Solution 2: Mutex / Locking
*   Thread A sees MISS. Acquires Lock "building_cache_key". Hits DB.
*   Threads B-Z see MISS. Try to acquire lock. Fail. Wait 100ms. Check Cache again. (It's now populated).

## 4. Cache Penetration
Attackers requesting Keys that don't exist (`id=-999`) to bypass cache and hammer DB.

### Solution: Bloom Filters
*   A probabilistic data structure that answers: "Definitely No" or "Maybe Yes".
*   Check Bloom Filter first. If it says "No", return 404 immediately. Don't touch Redis or DB.

## Glossary

*   **Bloom Filter**: A space-efficient probabilistic data structure that tests whether an element is a member of a set. It yields "possibly in set" or "definitely not in set".
*   **Cache-Aside (Lazy Loading)**: A strategy where the application manages the cache. It checks the cache first; if empty, it queries the DB and populates the cache.
*   **Cache Penetration**: A situation where requests for data that doesn't exist (e.g., id=-1) pass through the cache and hit the database, often used in attacks.
*   **Thundering Herd**: A race condition where many processes wake up simultaneously to update the same expired cache key, causing a spike in database load.
*   **TTL (Time To Live)**: A setting that defines how long a cache entry remains valid before it is discarded or refreshed.
*   **Write-Behind (Write-Back)**: A strategy where data is written to the cache first and acknowledged immediately, then asynchronously synced to the database. High performance, high risk.
*   **Write-Through**: A strategy where data is written to both the cache and the database simultaneously, ensuring consistency at the cost of write latency.
