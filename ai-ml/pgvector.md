# pgvector Guide (PostgreSQL)

pgvector is an open-source extension for PostgreSQL that enables vector similarity search. It transforms your relational database into a Vector Database.

## Core Concepts

### 1. The Vector Data Type
It adds a new data type `vector(N)` where N is the dimension (e.g., 1536 for OpenAI, 384 for MiniLM).

### 2. Indexing (HNSW & IVFFlat)
Scanning 1 million rows to compare cosine similarity is slow ("Exact Search"). pgvector supports indexes for "Approximate Search":
*   **HNSW (Hierarchical Navigable Small World)**: Faster, more accurate, but uses more RAM and builds slower. (Recommended).
*   **IVFFlat**: Uses less memory, but faster build times.

## How to use it

### 1. Enable Extension
```sql
CREATE EXTENSION vector;
```

### 2. Create Table
```sql
CREATE TABLE products (
    id bigserial PRIMARY KEY,
    name text,
    embedding vector(384) -- Dimension matches your model
);
```

### 3. Insert Data (Python/SQLAlchemy)
```python
from sqlalchemy import create_engine, text
# Assuming you have the 'pgvector' python package installed

engine = create_engine('postgresql://user:pass@localhost/db')

embedding = [0.1, 0.5, ...] # List of floats
conn.execute(
    text("INSERT INTO products (name, embedding) VALUES (:name, :emb)"),
    {"name": "Blue Shirt", "emb": embedding}
)
```

### 4. Query (Cosine Similarity)
The operator for cosine distance is `<=>`.
```sql
SELECT name, embedding
FROM products
ORDER BY embedding <=> '[0.1, 0.5, ...]'
LIMIT 5;
```

## Why use pgvector?
*   **Simplicity**: If you already use Postgres, you don't need to manage a separate Pinecone or Weaviate instance.
*   **ACID Compliance**: It's still Postgres. You get transactions, backups, and reliability for free.
*   **Joins**: You can do `JOIN orders ON products.id = ...` alongside your vector search.
