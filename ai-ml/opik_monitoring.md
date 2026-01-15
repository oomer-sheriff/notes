# Opik Guide (by Comet)

Opik is an open-source platform for evaluating, testing, and monitoring LLM applications.

## Core Concepts

### 1. Tracing vs Evaluation
*   **Tracing**: Recording what happened (Input -> Prompt -> LLM -> Output).
*   **Evaluation**: Scoring *how well* it happened.

### 2. Evaluators (Judges)
Opik allows you to define "Judges" (often another LLM like GPT-4) to score your responses.
*   **Correctness**: Does the answer match the ground truth?
*   **Hallucination**: Is the answer supported by the context?

## How to use it (Python)

Library: `opik`

```python
import opik
from opik.evaluation import evaluate
from opik.evaluation.metrics import Hallucination

# 1. Define your task
def my_llm_app(input_text):
    # Call OpenAI, etc.
    return "Paris"

# 2. Define Dataset
dataset = [
    {"input": "What is the capital of France?", "expected_output": "Paris"},
    {"input": "What is 2+2?", "expected_output": "4"}
]

# 3. Assess with Metrics
metrics = [Hallucination()]

# 4. Run Evaluation
eval_results = evaluate(
    dataset=dataset,
    task=my_llm_app,
    metrics=metrics
)

print(eval_results)
```

## Why use it?
*   **CI/CD for AI**: You wouldn't deploy code without Unit Tests. Opik lets you run "Unit Tests" for your Prompts/LLMs before you deploy.
*   **Comparison**: Did switching from GPT-3.5 to Llama-3 improve accuracy or hurt it? Opik gives you a score number to compare.
