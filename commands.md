# 🐳 Docker Commands Reference

A comprehensive reference of essential Docker commands for beginners, organized by category.

## Table of Contents

- [Container Management](#container-management)
- [Running Containers](#running-containers)
- [Inspecting Containers](#inspecting-containers)
- [Image Management](#image-management)
- [Volume Management](#volume-management)
- [Network Management](#network-management)
- [Cleanup Commands](#cleanup-commands)
- [System Information](#system-information)
- [Docker Compose (Bonus)](#docker-compose-bonus)

---

## Container Management

### `docker run`

**Description**: Create and start a new container from an image.

**Syntax**:

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

**Common Options**:

- `-d`: Run in detached mode (background)
- `-it`: Interactive mode with terminal
- `--name`: Assign a name to the container
- `-p`: Publish container ports to host
- `-v`: Mount volumes
- `--rm`: Automatically remove container when it exits
- `-e`: Set environment variables

**Examples**:

```bash
# Run nginx in background, map port 8080 to 80
docker run -d -p 8080:80 --name web-server nginx

# Run Ubuntu interactively with a bash shell
docker run -it ubuntu bash

# Run container that auto-removes when stopped
docker run --rm hello-world

# Run with environment variable
docker run -e POSTGRES_PASSWORD=mysecret -d postgres
```

---

### `docker start`

**Description**: Start one or more stopped containers.

**Syntax**:

```bash
docker start [OPTIONS] CONTAINER [CONTAINER...]
```

**Examples**:

```bash
# Start a single container
docker start my-container

# Start multiple containers
docker start container1 container2 container3

# Start and attach to container output
docker start -a my-container
```

**💡 Key Difference**: `docker start` vs `docker run`

- **`docker start`**: Starts an **existing** container that was previously stopped
- **`docker run`**: Creates a **new** container from an image and starts it

Think of it this way:

- `run` = create + start (new container)
- `start` = just start (existing container)

---

### `docker stop`

**Description**: Stop one or more running containers gracefully.

**Syntax**:

```bash
docker stop [OPTIONS] CONTAINER [CONTAINER...]
```

**Examples**:

```bash
# Stop a single container
docker stop my-container

# Stop multiple containers
docker stop web-app database cache

# Stop with timeout (default is 10 seconds)
docker stop -t 30 my-container
```

---

### `docker restart`

**Description**: Restart one or more containers.

**Syntax**:

```bash
docker restart [OPTIONS] CONTAINER [CONTAINER...]
```

**Examples**:

```bash
# Restart a container
docker restart my-app

# Restart with custom timeout
docker restart -t 5 my-app
```

---

### `docker pause`

**Description**: Pause all processes within one or more containers.

**Syntax**:

```bash
docker pause CONTAINER [CONTAINER...]
```

**Example**:

```bash
docker pause my-container
```

---

### `docker unpause`

**Description**: Unpause all processes within one or more containers.

**Syntax**:

```bash
docker unpause CONTAINER [CONTAINER...]
```

**Example**:

```bash
docker unpause my-container
```

---

### `docker rm`

**Description**: Remove one or more stopped containers.

**Syntax**:

```bash
docker rm [OPTIONS] CONTAINER [CONTAINER...]
```

**Common Options**:

- `-f`: Force removal of running container
- `-v`: Remove associated volumes

**Examples**:

```bash
# Remove a stopped container
docker rm my-container

# Force remove a running container
docker rm -f my-container

# Remove multiple containers
docker rm container1 container2

# Remove container and its volumes
docker rm -v my-container
```

---

### `docker kill`

**Description**: Kill one or more running containers (forceful stop).

**Syntax**:

```bash
docker kill [OPTIONS] CONTAINER [CONTAINER...]
```

**Example**:

```bash
# Force kill a container immediately
docker kill my-container
```

**💡 Note**: `docker stop` vs `docker kill`

- **`docker stop`**: Graceful shutdown (sends SIGTERM, waits, then SIGKILL)
- **`docker kill`**: Immediate termination (sends SIGKILL)

---

## Running Containers

### `docker exec`

**Description**: Execute a command in a running container.

**Syntax**:

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

**Common Options**:

- `-it`: Interactive terminal
- `-d`: Detached mode
- `-u`: Specify user

**Examples**:

```bash
# Open bash shell in running container
docker exec -it my-container bash

# Run a single command
docker exec my-container ls /app

# Execute as specific user
docker exec -u root my-container apt-get update

# Run command in background
docker exec -d my-container touch /tmp/newfile
```

---

### `docker attach`

**Description**: Attach local standard input, output, and error streams to a running container.

**Syntax**:

```bash
docker attach [OPTIONS] CONTAINER
```

**Example**:

```bash
# Attach to a running container
docker attach my-container
```

**💡 Note**: Use `Ctrl+P` then `Ctrl+Q` to detach without stopping the container.

---

## Inspecting Containers

### `docker ps`

**Description**: List running containers.

**Syntax**:

```bash
docker ps [OPTIONS]
```

**Common Options**:

- `-a`: Show all containers (including stopped)
- `-q`: Only display container IDs
- `-l`: Show latest created container
- `--filter`: Filter output

**Examples**:

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Show only container IDs
docker ps -q

# Filter by name
docker ps --filter "name=web"

# Filter by status
docker ps --filter "status=exited"
```

---

### `docker logs`

**Description**: Fetch logs from a container.

**Syntax**:

```bash
docker logs [OPTIONS] CONTAINER
```

**Common Options**:

- `-f`: Follow log output (real-time)
- `--tail`: Number of lines to show from end
- `-t`: Show timestamps
- `--since`: Show logs since timestamp

**Examples**:

```bash
# View container logs
docker logs my-container

# Follow logs in real-time
docker logs -f my-container

# Show last 100 lines
docker logs --tail 100 my-container

# Show logs with timestamps
docker logs -t my-container

# Show logs since specific time
docker logs --since 2024-01-01T00:00:00 my-container
```

---

### `docker inspect`

**Description**: Display detailed information about containers, images, or other Docker objects.

**Syntax**:

```bash
docker inspect [OPTIONS] NAME|ID [NAME|ID...]
```

**Examples**:

```bash
# Inspect a container
docker inspect my-container

# Get specific field (IP address)
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-container

# Inspect an image
docker inspect nginx:latest
```

---

### `docker top`

**Description**: Display running processes of a container.

**Syntax**:

```bash
docker top CONTAINER [ps OPTIONS]
```

**Example**:

```bash
# Show processes in container
docker top my-container
```

---

### `docker stats`

**Description**: Display live resource usage statistics for containers.

**Syntax**:

```bash
docker stats [OPTIONS] [CONTAINER...]
```

**Examples**:

```bash
# Show stats for all running containers
docker stats

# Show stats for specific containers
docker stats container1 container2

# Show stats once (no streaming)
docker stats --no-stream
```

---

### `docker port`

**Description**: List port mappings for a container.

**Syntax**:

```bash
docker port CONTAINER [PRIVATE_PORT[/PROTO]]
```

**Example**:

```bash
# Show all port mappings
docker port my-container

# Show specific port mapping
docker port my-container 80
```

---

## Image Management

### `docker images`

**Description**: List all Docker images on your system.

**Syntax**:

```bash
docker images [OPTIONS] [REPOSITORY[:TAG]]
```

**Common Options**:

- `-a`: Show all images (including intermediate)
- `-q`: Only display image IDs
- `--filter`: Filter output

**Examples**:

```bash
# List all images
docker images

# Show all images including intermediate
docker images -a

# Show only image IDs
docker images -q

# Filter by name
docker images nginx
```

---

### `docker pull`

**Description**: Download an image from a registry (Docker Hub by default).

**Syntax**:

```bash
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
```

**Examples**:

```bash
# Pull latest version
docker pull nginx

# Pull specific version
docker pull nginx:1.25

# Pull from specific registry
docker pull myregistry.com/myimage:latest
```

---

### `docker push`

**Description**: Upload an image to a registry.

**Syntax**:

```bash
docker push [OPTIONS] NAME[:TAG]
```

**Example**:

```bash
# Push image to Docker Hub
docker push myusername/myimage:latest
```

---

### `docker build`

**Description**: Build an image from a Dockerfile.

**Syntax**:

```bash
docker build [OPTIONS] PATH | URL | -
```

**Common Options**:

- `-t`: Name and tag for the image
- `-f`: Specify Dockerfile location
- `--no-cache`: Build without cache

**Examples**:

```bash
# Build image from current directory
docker build -t myapp:latest .

# Build with specific Dockerfile
docker build -t myapp:latest -f Dockerfile.dev .

# Build without cache
docker build --no-cache -t myapp:latest .
```

---

### `docker tag`

**Description**: Create a tag for an image.

**Syntax**:

```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

**Examples**:

```bash
# Tag an image
docker tag myapp:latest myapp:v1.0

# Tag for pushing to registry
docker tag myapp:latest myusername/myapp:latest
```

---

### `docker rmi`

**Description**: Remove one or more images.

**Syntax**:

```bash
docker rmi [OPTIONS] IMAGE [IMAGE...]
```

**Common Options**:

- `-f`: Force removal

**Examples**:

```bash
# Remove an image
docker rmi nginx:latest

# Force remove an image
docker rmi -f myapp:old

# Remove multiple images
docker rmi nginx:latest ubuntu:22.04 redis:alpine

# Remove image by ID
docker rmi abc123def456
```

---

### `docker save`

**Description**: Save one or more images to a tar archive.

**Syntax**:

```bash
docker save [OPTIONS] IMAGE [IMAGE...]
```

**Example**:

```bash
# Save image to file
docker save -o myapp.tar myapp:latest

# Save multiple images
docker save -o images.tar nginx:latest redis:alpine
```

---

### `docker load`

**Description**: Load an image from a tar archive.

**Syntax**:

```bash
docker load [OPTIONS]
```

**Example**:

```bash
# Load image from file
docker load -i myapp.tar
```

---

### `docker history`

**Description**: Show the history of an image (layers).

**Syntax**:

```bash
docker history [OPTIONS] IMAGE
```

**Example**:

```bash
# Show image history
docker history nginx:latest
```

---

## Volume Management

### `docker volume create`

**Description**: Create a new volume.

**Syntax**:

```bash
docker volume create [OPTIONS] [VOLUME]
```

**Examples**:

```bash
# Create a volume with auto-generated name
docker volume create

# Create a named volume
docker volume create my-data

# Create volume with specific driver
docker volume create --driver local my-volume
```

---

### `docker volume ls`

**Description**: List all volumes.

**Syntax**:

```bash
docker volume ls [OPTIONS]
```

**Examples**:

```bash
# List all volumes
docker volume ls

# Show only volume names
docker volume ls -q

# Filter dangling volumes
docker volume ls --filter dangling=true
```

---

### `docker volume inspect`

**Description**: Display detailed information about a volume.

**Syntax**:

```bash
docker volume inspect [OPTIONS] VOLUME [VOLUME...]
```

**Example**:

```bash
# Inspect a volume
docker volume inspect my-data
```

---

### `docker volume rm`

**Description**: Remove one or more volumes.

**Syntax**:

```bash
docker volume rm [OPTIONS] VOLUME [VOLUME...]
```

**Examples**:

```bash
# Remove a volume
docker volume rm my-data

# Remove multiple volumes
docker volume rm vol1 vol2 vol3
```

---

### `docker volume prune`

**Description**: Remove all unused volumes.

**Syntax**:

```bash
docker volume prune [OPTIONS]
```

**Example**:

```bash
# Remove all unused volumes
docker volume prune

# Remove without confirmation prompt
docker volume prune -f
```

---

### Using Volumes with Containers

**Named Volume**:

```bash
# Create and use a named volume
docker run -d -v my-data:/app/data --name myapp nginx
```

**Bind Mount** (mount host directory):

```bash
# Mount host directory into container
docker run -d -v /host/path:/container/path --name myapp nginx

# Current directory (Linux/Mac)
docker run -d -v $(pwd):/app --name myapp node:18

# Current directory (Windows PowerShell)
docker run -d -v ${PWD}:/app --name myapp node:18
```

**Anonymous Volume**:

```bash
# Docker creates an anonymous volume
docker run -d -v /app/data --name myapp nginx
```

---

## Network Management

### `docker network ls`

**Description**: List all networks.

**Syntax**:

```bash
docker network ls [OPTIONS]
```

**Example**:

```bash
# List all networks
docker network ls
```

---

### `docker network create`

**Description**: Create a new network.

**Syntax**:

```bash
docker network create [OPTIONS] NETWORK
```

**Examples**:

```bash
# Create a bridge network
docker network create my-network

# Create with specific driver
docker network create --driver bridge my-bridge-network
```

---

### `docker network connect`

**Description**: Connect a container to a network.

**Syntax**:

```bash
docker network connect [OPTIONS] NETWORK CONTAINER
```

**Example**:

```bash
# Connect container to network
docker network connect my-network my-container
```

---

### `docker network disconnect`

**Description**: Disconnect a container from a network.

**Syntax**:

```bash
docker network disconnect [OPTIONS] NETWORK CONTAINER
```

**Example**:

```bash
# Disconnect container from network
docker network disconnect my-network my-container
```

---

### `docker network inspect`

**Description**: Display detailed information about a network.

**Syntax**:

```bash
docker network inspect [OPTIONS] NETWORK [NETWORK...]
```

**Example**:

```bash
# Inspect a network
docker network inspect my-network
```

---

### `docker network rm`

**Description**: Remove one or more networks.

**Syntax**:

```bash
docker network rm NETWORK [NETWORK...]
```

**Example**:

```bash
# Remove a network
docker network rm my-network
```

---

### `docker network prune`

**Description**: Remove all unused networks.

**Syntax**:

```bash
docker network prune [OPTIONS]
```

**Example**:

```bash
# Remove all unused networks
docker network prune
```

---

## Cleanup Commands

### `docker container prune`

**Description**: Remove all stopped containers.

**Syntax**:

```bash
docker container prune [OPTIONS]
```

**Example**:

```bash
# Remove all stopped containers
docker container prune

# Remove without confirmation
docker container prune -f
```

---

### `docker image prune`

**Description**: Remove unused images.

**Syntax**:

```bash
docker image prune [OPTIONS]
```

**Common Options**:

- `-a`: Remove all unused images, not just dangling ones

**Examples**:

```bash
# Remove dangling images (untagged)
docker image prune

# Remove all unused images
docker image prune -a

# Remove without confirmation
docker image prune -f
```

---

### `docker system prune`

**Description**: Remove all unused containers, networks, images, and optionally volumes.

**Syntax**:

```bash
docker system prune [OPTIONS]
```

**Common Options**:

- `-a`: Remove all unused images, not just dangling
- `--volumes`: Prune volumes as well

**Examples**:

```bash
# Clean up everything unused
docker system prune

# Clean up everything including all images and volumes
docker system prune -a --volumes

# Clean without confirmation
docker system prune -f
```

**⚠️ Warning**: `docker system prune -a --volumes` is very aggressive and will remove:

- All stopped containers
- All networks not used by at least one container
- All images without at least one container associated
- All volumes not used by at least one container

---

## System Information

### `docker version`

**Description**: Show Docker version information.

**Syntax**:

```bash
docker version [OPTIONS]
```

**Example**:

```bash
# Show version information
docker version
```

---

### `docker info`

**Description**: Display system-wide information about Docker.

**Syntax**:

```bash
docker info [OPTIONS]
```

**Example**:

```bash
# Show system information
docker info
```

---

### `docker system df`

**Description**: Show Docker disk usage.

**Syntax**:

```bash
docker system df [OPTIONS]
```

**Examples**:

```bash
# Show disk usage summary
docker system df

# Show detailed disk usage
docker system df -v
```

---

## Docker Compose (Bonus)

Docker Compose is a tool for defining and running multi-container applications.

### `docker-compose up`

**Description**: Create and start containers defined in docker-compose.yml.

**Examples**:

```bash
# Start services
docker-compose up

# Start in background
docker-compose up -d

# Rebuild images before starting
docker-compose up --build
```

---

### `docker-compose down`

**Description**: Stop and remove containers, networks created by up.

**Examples**:

```bash
# Stop and remove containers
docker-compose down

# Also remove volumes
docker-compose down -v
```

---

### `docker-compose ps`

**Description**: List containers for a Compose project.

**Example**:

```bash
docker-compose ps
```

---

### `docker-compose logs`

**Description**: View output from containers.

**Examples**:

```bash
# View all logs
docker-compose logs

# Follow logs
docker-compose logs -f

# Logs for specific service
docker-compose logs web
```

---

## Quick Reference Table

| Task                         | Command                            |
| ---------------------------- | ---------------------------------- |
| Run a container              | `docker run -d --name myapp nginx` |
| List running containers      | `docker ps`                        |
| List all containers          | `docker ps -a`                     |
| Stop a container             | `docker stop myapp`                |
| Start a container            | `docker start myapp`               |
| Remove a container           | `docker rm myapp`                  |
| List images                  | `docker images`                    |
| Pull an image                | `docker pull nginx`                |
| Remove an image              | `docker rmi nginx`                 |
| View logs                    | `docker logs myapp`                |
| Execute command in container | `docker exec -it myapp bash`       |
| Create volume                | `docker volume create mydata`      |
| Clean up stopped containers  | `docker container prune`           |
| Clean up unused images       | `docker image prune -a`            |
| Clean up everything          | `docker system prune -a --volumes` |

---

## Important Differences

### `docker run` vs `docker start`

- **`docker run`**: Creates a NEW container from an image and starts it
- **`docker start`**: Starts an EXISTING container that was stopped

### `docker stop` vs `docker kill`

- **`docker stop`**: Graceful shutdown (gives container time to clean up)
- **`docker kill`**: Immediate termination (force stop)

### `docker rm` vs `docker rmi`

- **`docker rm`**: Removes containers
- **`docker rmi`**: Removes images

### `docker exec` vs `docker attach`

- **`docker exec`**: Runs a NEW process inside a running container
- **`docker attach`**: Attaches to the MAIN process of a container

### Named Volume vs Bind Mount vs Anonymous Volume

- **Named Volume**: `docker run -v my-data:/app/data` - Managed by Docker, survives container removal
- **Bind Mount**: `docker run -v /host/path:/app/data` - Links to specific host directory
- **Anonymous Volume**: `docker run -v /app/data` - Created automatically, harder to reference

---

## Tips for Using These Commands

1. **Use `--help`**: Add `--help` to any command to see all options

   ```bash
   docker run --help
   ```

2. **Tab Completion**: Most terminals support tab completion for Docker commands

3. **Container IDs**: You can use just the first few characters of a container ID

   ```bash
   docker stop abc  # Instead of abc123def456...
   ```

4. **Combine Commands**: Use command substitution to work with multiple containers

   ```bash
   # Stop all running containers
   docker stop $(docker ps -q)

   # Remove all containers
   docker rm $(docker ps -aq)
   ```

5. **Always Name Your Containers**: It's much easier to remember `my-database` than `quirky_newton`

---

Happy Dockerizing! 🐳

For more information, visit the [official Docker documentation](https://docs.docker.com/).
