# MongoDB Guide (NoSQL Internals)

The leading Document Database. Flexible, Scalable, JSON-like.

## 1. Core Concepts
*   **Document**: Data record (JSON-like). `{"name": "Oomer", "skills": ["Python", "K8s"]}`.
*   **Collection**: Table equivalent. Group of documents.
*   **BSON (Binary JSON)**: The storage format.
    *   Supports types JSON doesn't: `Date`, `ObjectId`, `Binary` (images).
    *   Traversable: Mongo can skip fields quickly to find data without parsing the whole text.
*   **Schema-less**: No migrations needed to add a field. (Double-edged sword: Application code must handle missing fields).

## 2. Architecture & Scaling

### Replica Set (High Availability)
*   **Primary Node**: Receives ALL Writes. Replicates to Secondaries.
*   **Secondary Node**: Read-Only copies.
*   **Election**: If Primary dies, Secondaries vote. One becomes the new Primary automatically.
*   **Oplog (Operations Log)**: Tailing log that Secondaries read to stay in sync (like Postgres WAL).

### Sharding (Horizontal Scaling)
*   **Mongos (Router)**: The proxy server app connects to. It looks like a single DB.
*   **Config Server**: Maps `Shard Key` to `Shard ID`.
*   **Shard**: A Replica Set holding a subset of data (e.g., Users A-M).
*   **Chunk Migration**: If one shard gets full, Mongo automatically moves "Chunks" of data to other shards (Balancer).

## 3. Aggregation Pipeline
The "SQL Group By on Steroids".
*   Concept: Pipe documents through stages.
    ```javascript
    db.orders.aggregate([
      { $match: { status: "A" } },             // WHERE status = 'A'
      { $group: { _id: "$cust_id", total: { $sum: "$amount" } } }, // GROUP BY cust_id, SUM(amount)
      { $sort: { total: -1 } }                 // ORDER BY total DESC
    ])
    ```

## 4. Modeling Patterns
*   **Embedding**: Store `Address` inside `User`.
    *   *Pros*: Fast (1 Read). Atomic updates.
    *   *Cons*: Max document size (16MB). Duplication.
*   **Referencing (Normalized)**: Store `user_id` inside `Address`.
    *   *Pros*: Small logic. No 16MB limit.
    *   *Cons*: Requires `$lookup` (JOIN) which is slow in distributed systems.

## 5. Storage Engine (WiredTiger)
*   **Compression**: Snappy (default) or Zlib. Significant disk savings vs Postgres/MySQL.
*   **Document Level Locking**: Writes only lock the specific document, not the whole collection.

## Glossary
*   **BSON**: Binary JSON. Mongo's storage format.
*   **Oplog**: Operations Log. Used for replication.
*   **Replica Set**: Group of mongod processes maintaining the same data set.
*   **Sharding**: Distributing data across multiple machines.
