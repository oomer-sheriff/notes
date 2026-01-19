# Docker Tutorial & Internals (Deep Dive)

Docker is a platform for developing, shipping, and running applications. It separates your applications from your infrastructure.

## 1. Core Concepts (Under the Hood)

### Images & Layers (Union File System)
A Docker image is read-only template. It is built up from a series of layers.
*   **Instruction = Layer**: Each line in a `Dockerfile` (`RUN`, `COPY`, `ADD`) creates a new layer.
*   **Caching**: If you change line 5, Docker reuses cached layers for lines 1-4.
*   **Best Practice**: Put frequent changes (source code) at the bottom, and infrequent changes (installing `apt` packages) at the top.

### Containers
A container is a runnable instance of an image.
*   **Write Layer**: When a container starts, Docker adds a thin read-write layer on top of the image. All changes happen here. When the container is deleted, this layer is lost (unless using Volumes).

## 2. The Dockerfile (Optimized)

### Multi-Stage Builds (The Pro Move)
Reduce image size by separating "Build tools" from "Runtime".

**Scenario**: You need `gcc` to compile packages, but you don't need `gcc` in production.

```dockerfile
# STAGE 1: Builder
FROM python:3.9-slim as builder

WORKDIR /app
# Install compilers
RUN apt-get update && apt-get install -y gcc

# Create virtual environment & install deps
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install -r requirements.txt

# STAGE 2: Runner (Tiny)
FROM python:3.9-slim

WORKDIR /app
# Copy ONLY the virtual environment from Stage 1
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY . .
CMD ["python", "app.py"]
```
*Result*: Image size drops from ~800MB to ~100MB.

## 3. Data Persistence (Volumes)
Containers are ephemeral. Data is lost on restart.

| Type | Syntax | Description | Use Case |
| :--- | :--- | :--- | :--- |
| **Volume** | `-v my_vol:/data` | Stored in `/var/lib/docker/volumes`. Managed by Docker. | DB Data, Persistent application state. |
| **Bind Mount** | `-v ./code:/app` | Maps a folder on Host to Container. | **Development**. Edit code on host, see changes in container. |
| **tmpfs** | `--tmpfs /app/cache` | Stored in Host RAM. Never touches disk. | Fast temporary cache, Security (secrets). |

## 4. Networking
How containers talk.

*   **Bridge (Default)**: Private internal network. Containers get internal IPs (172.17.x.x). Use `pvernet` or `--link` (deprecated) or DNS by container name (Docker Compose default).
*   **Host**: Removes network isolation. Container uses Host's IP and Ports directly.
    *   *Case*: Performance (skip NAT), or specialized networking needs.
    *   *Command*: `docker run --network host ...`
*   **None**: No networking. Good for secure batch jobs.
*   **Overlay**: Spans multiple Docker Daemon hosts (Swarm/K8s).

## 5. Docker Compose (Orchestration for Dev)
Manage multiple containers (App + DB + Redis) via YAML.

```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app          # Bind mount for Hot Reload
    depends_on:
      - db
      - redis
    environment:
      - DB_HOST=db

  db:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data # Named Volume

  redis:
    image: redis:alpine

volumes:
  postgres_data: # Define volume persistence
```
