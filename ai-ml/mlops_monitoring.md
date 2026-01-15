# MLOps & AI Monitoring

Deploying models is easy; keeping them working is hard.

## 1. LLM Observability
Traditional monitoring (CPU, RAM) isn't enough for AI. You need to verify the *quality* of the output.

### Arize AI / Opik
*   **What**: Platforms specifically for ML monitoring.
*   **Key Metrics**:
    *   **Latency**: How long did the Token Generation take? (Time to First Token vs Total Time).
    *   **Hallucination Rate**: Is the model making things up? (Requires "Evaluation" judges).
    *   **Embedding Drift**: Has the meaning of user queries changed over time? (e.g., "Corona" meant beer in 2019, Virus in 2020).
    *   **Relevance**: In RAG, did the retrieved chunk actually answer the question?

## 2. Deployment Strategies

### GPU Offloading (from VTON project)
*   **Problem**: Models (Stable Diffusion + ControlNet) are huge (10GB+). Consumer GPUs have 4GB-8GB VRAM.
*   **Solution**: CPU Offload / Sequential Execution.
    *   Load Model A -> GPU -> Run -> Move to CPU RAM.
    *   Load Model B -> GPU -> Run -> Move to CPU RAM.
    *   *Trade-off*: Slower inference time, but allows running massive pipelines on cheap hardware.

### Event-Driven Inference
*   **Architecture**: API (FastAPI) -> Broker (RabbitMQ/Redis) -> Worker (Celery/K8s Pod).
*   **Why**:
    *   Decouples the user request from the heavy compute.
    *   Allows "Bursty" auto-scaling (Scale process based on Queue Length, not just CPU usage).
    *   Prevents API timeouts (HTTP times out in 30s; Video generation takes 5 mins).
