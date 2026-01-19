# RAG & Vector Search (Deep Dive)

Retrieval-Augmented Generation: Giving the LLM a textbook so it stops hallucinating.

## 1. The Pipeline: Naive vs Advanced

### Naive RAG
1.  Chunk Text.
2.  Embed chunks (Cosine Similarity).
3.  Query: "What is X?" -> Find top 3 chunks.
4.  Answer: "Based on [Chunks], X is..."

### Advanced RAG Techniques

#### A. Hybrid Search (Keyword + Vector)
*   **Problem**: "Who is Oomer?" (Vector search is good). "Error code 503" (Vector search fails, keywords are exact).
*   **Solution**: Run BM25 (Keyword) AND Dense Retrieval (Vector). **Reciprocal Rank Fusion (RRF)** combines the results.

#### B. Re-ranking (The Judge)
*   **Problem**: Vector search is fast (Approximate) but dumb. It retrieves top 50 candidates.
*   **Solution**: Use a **Cross-Encoder** (Slow, Accurate) to re-score the top 50.
    *   *Step 1*: Retrieve 50 docs via Vector DB (0.01s).
    *   *Step 2*: Re-ranker model reads all 50 + Query and sorts them (0.5s).
    *   *Step 3*: Give top 5 to LLM.

#### C. HyDE (Hypothetical Document Embeddings)
*   **Logic**: Users ask bad questions. "Login error".
*   **Step 1**: Ask LLM to *hallucinate* an answer. "Login errors are caused by..."
*   **Step 2**: Embed the *hallucination*.
*   **Step 3**: Search for documents similar to the hallucination. (Matches better than the short query).

#### D. Parent-Child Chunking
*   **Index**: Small chunks (100 words) for high precision search.
*   **Retrieve**: The *Parent* chunk (1000 words) to give the LLM more context.

## 2. Vector Databases (Deep Dive)

| DB | Type | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Pinecone** | Managed | Easy, Serverless. | Expensive, Closed Source. |
| **pgvector** | Postgres Ext | ACID, JOINS, familiar. | Slower than specialized DBs. |
| **Qdrant** | Specialized (Rust) | Fast, Filtering is great. | Yet another infrastructure piece. |
| **Chroma** | Local / Embedded | Runs in Python RAM. Great for dev. | Not for production scale. |
