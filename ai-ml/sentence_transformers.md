# Sentence Transformers Guide

Sentence Transformers (`sentence-transformers`) is a Python framework for state-of-the-art sentence, text, and image embeddings.

## Core Concepts

### 1. Embeddings
It converts text into a fixed-size vector of numbers.
*   "Hello World" -> `[0.1, 0.4, -0.2, ...]` (384 dimensions).
*   Models are trained so that similar sentences have closer vectors (Cosine Similarity).

### 2. Standard Models
*   `all-MiniLM-L6-v2`: Best balance of speed and quality. Small, fast, good for most use cases.
*   `all-mpnet-base-v2`: Higher quality, but slower and larger.

## How to use it (Python)

Library: `pip install sentence-transformers`

### 1. Basic Usage
```python
from sentence_transformers import SentenceTransformer

# Load model (downloads automatically)
model = SentenceTransformer('all-MiniLM-L6-v2')

sentences = [
    "This is an example sentence",
    "Each sentence is converted"
]

# Generate embeddings
embeddings = model.encode(sentences)

print(embeddings.shape) 
# Output: (2, 384)
```

### 2. Semantic Search (Manual)
```python
from sentence_transformers import util

query_emb = model.encode("Example query")
doc_emb = model.encode(["Doc 1", "Doc 2", "example sentence"])

# Compute cosine similarity
scores = util.cos_sim(query_emb, doc_emb)

print(scores)
```

## Why use it?
*   **Local**: Runs entirely on your machine/server. No API keys (like OpenAI), no cost per token.
*   **Privacy**: Data never leaves your infrastructure.
*   **Fine-tuning**: You can easily fine-tune these models on *your* specific domain data (e.g., Medical or Legal text) to outperform general models like GPT-4 embeddings.
