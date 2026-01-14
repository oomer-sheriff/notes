# Essential Docker Commands

## Container Management

| Command | Description |
|---------|-------------|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker run <image>` | Create and start a container |
| `docker start <container>` | Start a stopped container |
| `docker stop <container>` | Stop a running container |
| `docker restart <container>` | Restart a container |
| `docker rm <container>` | Remove a container |
| `docker logs <container>` | View container logs |
| `docker logs -f <container>` | Follow container logs (live) |
| `docker exec -it <container> bash` | Open a shell inside a running container |

## Image Management

| Command | Description |
|---------|-------------|
| `docker images` | List all images |
| `docker pull <image>` | Download an image |
| `docker build -t <name> .` | Build an image from Dockerfile |
| `docker rmi <image>` | Remove an image |
| `docker tag <image> <new-tag>` | Tag an image |

## Cleanup Commands

| Command | Description |
|---------|-------------|
| `docker system df` | Show disk usage |
| `docker system prune` | Remove unused data (stopped containers, dangling images, networks) |
| `docker system prune -a` | Remove ALL unused data (including unused images) |
| `docker image prune` | Remove dangling images |
| `docker container prune` | Remove stopped containers |
| `docker volume prune` | Remove unused volumes |
| `docker builder prune` | Clear build cache |

## Docker Compose

| Command | Description |
|---------|-------------|
| `docker compose up` | Start services |
| `docker compose up -d` | Start services in background |
| `docker compose down` | Stop and remove services |
| `docker compose logs` | View logs |
| `docker compose build` | Build/rebuild services |
| `docker compose ps` | List containers |

## Volumes & Networks

| Command | Description |
|---------|-------------|
| `docker volume ls` | List volumes |
| `docker volume create <name>` | Create a volume |
| `docker network ls` | List networks |
| `docker network create <name>` | Create a network |

## Useful Flags

- `-d` — Run in detached mode (background)
- `-it` — Interactive terminal
- `-p 8080:80` — Map host port 8080 to container port 80
- `-v /host:/container` — Mount a volume
- `--rm` — Remove container after it exits
- `--name` — Assign a name to the container

## Quick Cleanup

```bash
# See what's using space
docker system df

# Nuclear option - clears everything unused
docker system prune -a --volumes
```
