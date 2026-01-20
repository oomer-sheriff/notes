# Backend Architecture Patterns

Choosing the right structure for your application is the first major decision.

## 1. Monolithic Architecture
The classic approach. All code (UI, API, DB Access, Background Jobs) lives in **one** codebase and is deployed as **one** unit.

*   **Pros**: Simple to develop (one repo), simple to deploy (one binary/container), debugging is easy (trace requests in one process).
*   **Cons**:
    *   **Scaling**: You have to scale the *entire* app even if only the "Image Processing" part is slow.
    *   **Coupling**: A bug in the Billing module might crash the entire User Login system.
    *   **Tech Stack Lock**: Hard to write one part in Python and another in Go.

## 2. Microservices Architecture
Splitting the application into small, independent services that talk via APIs (HTTP/gRPC) or Message Queues.

*   **Pros**:
    *   **Independent Scaling**: Scale the "Video Worker" service to 100 instances, keep "User Service" at 2.
    *   **Fault Isolation**: If the "Recommendation Service" crashes, the rest of the app (like "Login") still works.
    *   **Polyglot**: Use Python for AI, Go for high-performance networking, Node.js for IO.
*   **Cons**: **Complexity**. Distributed transactions are hard. Monitoring is hard (Distributed Tracing). Network latency.

### The "Distributed Monolith" Trap
Avoid splitting services *too* small where they depend on each other for everything. If Service A *needs* Service B to answer a request, they are coupled.

## 3. Serverless (Function-as-a-Service)
You write single functions (e.g., `process_image()`) and upload them to AWS Lambda / Azure Functions.

*   **Pros**:
    *   **No Ops**: No servers to patch/manage.
    *   **Cost**: Pay *only* when code runs (per 100ms). $0 cost when idle.
    *   **Auto-scaling**: Scales from 0 to 10,000 requests instantly.
*   **Cons**:
    *   **Cold Starts**: The first request after being idle takes 1-2 seconds (to boot the container).
    *   **Limits**: Execution time limits (usually 15 mins), memory limits.
    *   **Vendor Lock-in**: Hard to move from AWS Lambda to Google Cloud Functions.

## Summary: When to use what?
*   **Monolith**: Startups, MVP, Small-Medium teams. (Don't prematurely optimize!).
*   **Microservices**: Large mature teams, distinct domains (e.g., Uber has Payment, Maps, Rider, Driver services).
*   **Serverless**: Event-driven tasks (Image resizing, Cron jobs, Webhooks).

## Glossary

*   **Cold Start**: The delay in execution when a Serverless function is invoked after a period of inactivity, caused by the provider initializing a new container.
*   **Microservices**: An architectural style where an application is composed of small, independent services that communicate over a network (HTTP/gRPC).
*   **Monolith**: A traditional architecture where the entire application is built as a single, unified unit.
*   **Polyglot**: Using multiple programming languages or data storage technologies within a single system to use the "right tool for the job".
*   **Serverless (FaaS)**: A cloud computing model where the cloud provider manages the infrastructure, and developers just deploy code (functions) that runs in response to events.
