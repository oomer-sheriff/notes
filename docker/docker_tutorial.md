# Docker & Docker Compose Tutorial

This tutorial explains how to containerize applications using **Dockerfiles** and orchestrate them using **Docker Compose**.

---

## Part 1: The Dockerfile

### What is it?
A `Dockerfile` is a text document that contains all the commands a user could call on the command line to assemble an image. Think of it as a **blueprint** or **recipe** for creating a container.

### Why use it?
- **Reproducibility**: Ensures the application runs exactly the same way on every machine (dev, stage, prod).
- **Isolation**: Dependencies are bundled inside the container, not installed on your host OS.
- **Portability**: You can share the image with anyone who has Docker installed.

### Anatomy of a Dockerfile

Here creates the essential instructions:

| Instruction | Description | Example |
| :--- | :--- | :--- |
| `FROM` | Defines the base image to start from (OS or language runtime). | `FROM python:3.9-slim` |
| `WORKDIR` | Sets the working directory inside the container for subsequent commands. | `WORKDIR /app` |
| `COPY` | Copies files from your host machine into the container. | `COPY . .` |
| `RUN` | Executes commands *during the build process* (installing packages). | `RUN pip install flask` |
| `EXPOSE` | Informs Docker that the container listens on specific ports at runtime. | `EXPOSE 5000` |
| `CMD` | The command to run when the container *starts*. | `CMD ["python", "app.py"]` |

### Step-by-Step Example

Let's say you have a simple Python script `app.py`.

1. **Create the `Dockerfile`** (no extension):

```dockerfile
# 1. Base Image: Start with Python 3.10 installed on Linux
FROM python:3.10-slim

# 2. Work Directory: Create and set /app as the current folder
WORKDIR /app

# 3. Dependencies: Copy requirements first (for caching efficiency)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 4. Source Code: Copy the rest of your app code
COPY . .

# 5. Documentation: Tell users this app uses port 8000
EXPOSE 8000

# 6. Startup Command: How to run the app
CMD ["python", "app.py"]
```

2. **Build the Image**:
   This compiles the recipe into a runnable image.
   ```bash
   docker build -t my-python-app .
   ```
   * `-t my-python-app`: Tags (names) the image.
   * `.`: Looks for the Dockerfile in the current directory.

3. **Run the Container**:
   ```bash
   docker run -p 8080:8000 my-python-app
   ```
   * `-p 8080:8000`: Maps port 8080 on your machine to 8000 inside the container.

---

## Part 2: Docker Compose

### What is it?
Docker Compose is a tool for defining and running multi-container Docker applications. It uses a YAML file (`docker-compose.yml`) to configure your application's services.

### Why use it?
- **Orchestration**: Manage multiple containers (e.g., App + Database + Redis) with one command.
- **Simplified Networking**: Containers in the same compose file can talk to each other by service name (e.g., `db`) without worrying about IP addresses.
- **Configuration as Code**: No need to remember long `docker run` commands with extensive flags.

### Anatomy of docker-compose.yml

| Key | Description |
| :--- | :--- |
| `version` | The version of the Compose file format (e.g., "3.8"). |
| `services` | The containers you want to run. |
| `volumes` | Persist data so it survives when containers are deleted. |
| `networks` | custom networks to isolate containers. |

### Step-by-Step Example

Let's add a **Redis** database to our Python app.

1. **Create `docker-compose.yml`**:

```yaml
version: "3.8"

services:
  # Service 1: Our Python App
  web:
    build: .                          # Build from Dockerfile in current dir
    ports:
      - "8080:8000"                   # Map Host:Container ports
    volumes:
      - .:/app                        # Live reload: Sync host folder to container
    environment:
      - REDIS_HOST=cache              # Tell app where to find Redis (service name)
    depends_on:
      - cache                         # Wait for Redis to start first

  # Service 2: Redis Database
  cache:
    image: redis:alpine               # Download pre-built image from Docker Hub
    restart: always                   # Restart if it crashes
```

### How to use it

| Task | Command | Description |
| :--- | :--- | :--- |
| **Start** | `docker compose up` | Builds (if needed) and starts all services. |
| **Start (Background)** | `docker compose up -d` | Starts services in "detached" mode (background). |
| **Stop** | `docker compose down` | Stops and removes containers and networks. |
| **View Logs** | `docker compose logs -f` | Follows the logs of all services. |
| **Rebuild** | `docker compose up --build` | Forces a rebuild of the images. |

---

## Summary of Workflow

1. **Code** your application.
2. **Write a Dockerfile** to define the environment for that single app.
3. **Write a docker-compose.yml** to define how that app interacts with other services (databases, caches, etc.).
4. Run `docker compose up` to spin up the entire stack.
