# Arize AI Guide

Arize is an ML Observability platform. It focuses on detecting issues in deployed models (both classic ML and LLMs).

## Core Concepts

### 1. Monitor for "Drift"
*   **Data Drift**: The inputs have changed. (e.g., You trained a model on 2020 data, but users are asking about 2025 events).
*   **Concept Drift**: The relationship between input and output changed. (e.g., "Sick" meant Flu before 2020, now implies COVID).

### 2. LLM Evaluation (Tracing)
For LLMs, Arize provides tracing tools (Phoenix).
*   **Retrieval Evaluation**: In RAG, did we find the right document?
    *   *Metric*: Context Precision / Context Recall.
*   **Generation Evaluation**: Did the LLM answer correctly?
    *   *Metric*: Hallucination Rate, Toxicity.

## How to use it (Phoenix - Open Source)

Arize has an open-source library called `phoenix`.

```python
import phoenix as px
from phoenix.trace.langchain import LangChainInstrumentor

# 1. Launch UI
session = px.launch_app()

# 2. auto-instrument your LangChain app
LangChainInstrumentor().instrument()

# 3. Running your app now sends traces to Phoenix
# ... run your chain ...

print(f"View traces at {session.url}")
```

## Why use it?
*   **Troubleshooting**: When a user complains "The bot gave a bad answer", you can look at the Trace, see exactly what chunks were retrieved, and identified if it was a Retrieval Failure or an LLM Failure.
