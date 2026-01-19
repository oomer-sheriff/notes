# Docker Command Reference (Cheatsheet)

Quick reference for essential Docker operations.

## 1. Lifecycle (Start/Stop)

| Command | Description |
| :--- | :--- |
| `docker run -d --name myapp -p 80:80 nginx` | Run container in background, map port 80. |
| `docker run -it ubuntu bash` | Run interactive terminal inside container. |
| `docker run --rm busybox` | Run and **automatically delete** container after exit. |
| `docker stop <id>` | Graceful stop (SIGTERM). |
| `docker kill <id>` | Force stop (SIGKILL). |
| `docker restart <id>` | Stop and Start. |

## 2. Information & Logs

| Command | Description |
| :--- | :--- |
| `docker ps -a` | List all containers (running and stopped). |
| `docker images` | List downloaded images. |
| `docker logs -f <id>` | Follow log output (tail). |
| `docker inspect <id>` | Show low-level JSON details (IP, Mounts, Env Vars). |
| `docker stats` | Live stream of CPU/RAM usage. |
| `docker diff <id>` | Show file changes in container filesystem. |

## 3. Execution & Debugging

| Command | Description |
| :--- | :--- |
| `docker exec -it <id> bash` | Shell **into** a running container. |
| `docker cp foo.txt <id>:/tmp/` | Copy file host -> container. |
| `docker cp <id>:/tmp/bar.txt .` | Copy file container -> host. |
| `docker history <image>` | Show layers of an image. |

## 4. Cleanup (Space Management)
**Warning**: These are destructive.

| Command | Description |
| :--- | :--- |
| `docker system prune` | Remove stopped containers, unused networks, and dangling images. |
| `docker system prune -a` | Remove ALL unused images (even tagged ones). |
| `docker volume prune` | Remove unused volumes. (DATA LOSS RISK). |
| `docker rmi <image>` | Remove specific image. |
| `docker rm <id>` | Remove specific container. |

## 5. Building

| Command | Description |
| :--- | :--- |
| `docker build -t myapp:v1 .` | Build image from Dockerfile in current dir. |
| `docker build -f Dockerfile.dev .` | Build using specific file name. |
| `docker build --no-cache .` | Rebuild everything from scratch (ignore layer cache). |

## 6. Docker Compose

| Command | Description |
| :--- | :--- |
| `docker-compose up -d` | Start services in background. |
| `docker-compose down` | Stop and remove containers/networks. |
| `docker-compose down -v` | Stop, remove containers, AND **delete volumes**. |
| `docker-compose logs -f` | Tail logs of all services. |
| `docker-compose build` | Rebuild images. |
