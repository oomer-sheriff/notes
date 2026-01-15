# RAG, Vector Search & Embeddings

Retrieval-Augmented Generation (RAG) combines the power of LLMs with external, private data.

## 1. Vector Embeddings
Before we search, we need to convert text into numbers.
*   **What**: An embedding is a dense vector (list of floats, e.g., `[0.1, -0.5, 0.8...]`) representing semantic meaning.
*   **Why**: "King" - "Man" + "Woman" ≈ "Queen". Math works on meaning.
*   **Models**: `sentence-transformers` (e.g., `all-MiniLM-L6-v2`) is a popular local library for generating these.

## 2. Vector Databases
 specialized DBs to store and search these vectors efficiently.

### pgvector (PostgreSQL)
*   **What**: An extension for Postgres.
*   **Why**: If you already use Postgres, you don't need a separate DB. Keeps relational data and vectors together.
*   **How**:
    ```sql
    CREATE EXTENSION vector;
    CREATE TABLE items (id bigserial PRIMARY KEY, embedding vector(384));
    SELECT * FROM items ORDER BY embedding <-> '[...]' LIMIT 5; -- KNN search
    ```

### ClickHouse (ClickHouse Vector Search)
*   **What**: A columnar OLAP database known for speed. It added vector search.
*   **Why**: Extreme performance on massive datasets. Good for analytics + search.

## 3. RAG Architecture (Retrieval-Augmented Generation)
1.  **Ingest**: Read PDFs/Docs -> Chunk them (split into small pieces) -> Embed -> Store in DB.
2.  **Retrieve**: User Query -> Embed Query -> Search DB for top K similar chunks.
3.  **Generate**: Feed chunks + Query to LLM ("Answer the query using these chunks").

### Advanced RAG Techniques (from your resume)

#### A. Hybrid Search
*   **Problem**: Semantic search misses exact keywords (e.g., SKU numbers, names).
*   **Solution**: Combine **Vector Search** (Semantic) + **Keyword Search** (BM25/TF-IDF).
*   **Re-ranking**: Take top 50 results from both, run them through a "Cross-Encoder" model to re-score them accurately, pick top 5.

#### B. Contextual Chunking
*   **Problem**: Splitting text blindly breaks context.
*   **Solution**: Intelligent splitting.
    *   *RecursiveCharacterTextSplitter*: Splits by paragraphs, then sentences.
    *   *Semantic Chunking*: Splits when the topic changes (based on cosine similarity).

#### C. Latency Monitoring (Arize / Opik)
*   **Why**: LLMs are slow. You need to know *where* the time goes (Retrieval? LLM Generation? Network?).
*   **Arize**: Observability platform to track embedding drift and retrieval quality.
