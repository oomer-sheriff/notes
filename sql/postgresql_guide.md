# PostgreSQL Guide (Advanced Internals)

The "World's Most Advanced Open Source Relational Database".

## 1. Architecture Internals
Unlike MySQL (Thread-based), Postgres is **Process-based**.

*   **Postmaster (Main Process)**: Starts everything. Listens on Port 5432. Spawns a new process (`fork()`) for every connection.
*   **Shared Buffers**: RAM area used to cache table data (8kB Pages).
*   **WAL (Write Ahead Log)**: The "Black Box" recorder.
    *   **Rule**: *Log before Data*. Before writing to the table (Heap), Postgres writes the change to the WAL on disk (`fsync`).
    *   **Crash Recovery**: If power fails, Postgres replays the WAL to restore state.
    *   **Replication**: Streaming the WAL to another server creates a Read Replica.

## 2. MVCC (Multi-Version Concurrency Control)
How Postgres handles locking without blocking readers.

*   **Concept**: When you `UPDATE` a row, Postgres does **NOT** overwrite the old row.
    *   It marks the old row as "Dead" (invisible to new transactions).
    *   It inserts a **NEW** row (Live).
*   **Result**: Readers reading the old row are not blocked by Writers creating the new row.
*   **Bloat**: If you update a row 1000 times, you have 1000 versions on disk.
*   **VACUUM**: The garbage collector. It visits pages, finds "Dead" rows that are no longer visible to any active transaction, and marks the space as reusable.

## 3. Advanced Features

### JSONB (Binary JSON)
Bringing NoSQL power to SQL.
*   **JSON**: Stored as text. Slow to query. preserving whitespace.
*   **JSONB**: Stored as binary. Indexed. Fast.
*   **Indexing**: Gin Index (`USING gin (data)`).
    ```sql
    -- Find users where metadata->tags contains 'vip'
    SELECT * FROM users WHERE metadata @> '{"tags": ["vip"]}';
    ```

### Extensions
Postgres is extensible.
*   **PostGIS**: Turns Postgres into a Geospatial DB (Maps, lat/long).
*   **pgvector**: Adds Vector Search (Embeddings) for AI.
*   **TimescaleDB**: Adds Time-Series optimization.

## 4. Performance Tuning
*   `work_mem`: RAM allowed for sorting/hashing per query. If query exceeds this, it spills to disk (Temp files = Slow).
*   `maintenance_work_mem`: RAM for `VACUUM` and `CREATE INDEX`.
*   `effective_cache_size`: Tells the Query Planner how much RAM the OS has for file caching (helps it choose Index Scan vs Seq Scan).

## 5. TOAST (The Oversized Attribute Storage Technique)
*   **Page Size**: 8kB.
*   **Problem**: What if you store a 1MB Image?
*   **Solution**: Postgres slices the big data into typically 2kB chunks and stores them in a separate "TOAST Table", keeping only a pointer in the main table.

## Glossary
*   **MVCC**: Multi-Version Concurrency Control. A method to handle concurrent access by keeping multiple versions of a row.
*   **TOAST**: Mechanism to store large columns (TEXT, BLOB) off-page.
*   **VACUUM**: Examples of maintenance processes to reclaim storage occupied by dead tuples.
*   **WAL**: Write Ahead Log. Transaction log ensuring durability.
