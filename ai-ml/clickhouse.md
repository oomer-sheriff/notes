# ClickHouse Vector Search Guide

ClickHouse is an open-source, column-oriented OLAP (Online Analytical Processing) database management system. It recently added support for vector search, making it a powerful hybrid for analytics and AI.

## Core Concepts

### 1. Columnar Storage
Unlike traditional DBs (Postgres, MySQL) that store data by row, ClickHouse stores by **column**.
*   **Why**: Analytics queries usually ask "What is the average price?" (scans 1 column). Row-stores scan specific rows (all columns).
*   **Result**: 100x faster for analytical queries on massive datasets.

### 2. Vector Search (The Update)
ClickHouse supports the `DistanceFunction` and `Annoy` (Approximate Nearest Neighbors) indices to store and search embedding vectors.

## How to use it (Python)

Library: `clickhouse-connect`

### 1. Setup Table
```sql
CREATE TABLE items (
    id UInt64,
    description String,
    embedding Array(Float32),
    INDEX ann_index embedding TYPE annoy('L2Distance', 100) GRANULARITY 5
) ENGINE = MergeTree()
ORDER BY id;
```

### 2. Insert & Search Python Code
```python
import clickhouse_connect

client = clickhouse_connect.get_client(host='localhost')

# Insert
client.insert('items', [
    [1, 'Red T-Shirt', [0.1, 0.2, ...]],
    [2, 'Blue Jeans', [0.5, 0.1, ...]]
], column_names=['id', 'description', 'embedding'])

# Search (Find nearest neighbor)
query_vector = [0.11, 0.21, ...] # User query embedding

# ClickHouse uses L2Distance function
result = client.query(f"""
    SELECT id, description, L2Distance(embedding, {query_vector}) as dist
    FROM items
    ORDER BY dist ASC
    LIMIT 5
""")
print(result.result_rows)
```

## Why use ClickHouse for Vectors?
*   **Scale**: It is designed for Petabytes. Most specialized Vector DBs choke at that scale.
*   **Hybrid**: You can do `WHERE category = 'Shoes' AND L2Distance(...) < 0.5`. Filtering + Semantic Search in one engine.
*   **Cost**: It compresses data extremely well, saving disk space.
