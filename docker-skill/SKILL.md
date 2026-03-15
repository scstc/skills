---
name: docker-commands
description: Docker container operation tool. Helps execute docker run, build, ps, pull, push and other commands to manage images and containers. Automatically triggers when user mentions docker, container, image, containerization, k8s, kubernetes, or docker-compose.
---

# Docker Commands Skill

## Overview

This skill helps users execute Docker-related commands, including:
- Image operations: pull, build, tag, push, rmi, images
- Container operations: run, start, stop, restart, rm, ps, logs, exec, inspect
- Docker Compose: up, down, ps, logs
- Networks and volumes: network, volume related operations

## Usage Scenarios

When user requests:
- "Run an nginx container"
- "List running containers"
- "Build this Dockerfile"
- "Stop all containers"
- "Pull the latest ubuntu image"

And any other Docker-related operations.

## Execution Flow

### 1. Pre-check: Verify Docker Installation

Before executing any Docker command, verify that Docker is installed and accessible:

```bash
docker --version
```

If the command fails (docker not found or not installed):
1. Inform the user that Docker is required but not installed
2. Provide installation instructions:
   - **Windows**: Install Docker Desktop from https://www.docker.com/products/docker-desktop
   - **macOS**: Install Docker Desktop from https://www.docker.com/products/docker-desktop
   - **Linux**: Use package manager, e.g., `sudo apt-get install docker.io` (Ubuntu) or `sudo yum install docker` (CentOS)
3. Ask user to install Docker and try again
4. Do NOT proceed with Docker commands until installation is confirmed

### 2. Analyze User Request

Understand what operation the user wants:
- Image related? → Use docker image commands
- Container related? → Use docker container commands
- Compose related? → Use docker compose commands

### 3. Build Command

Construct the correct command based on operation type:

**Image Operations:**
```bash
# List images
docker images
docker image ls

# Pull image
docker pull <image>:<tag>

# Build image
docker build -t <name>:<tag> <context>

# Remove image
docker rmi <image_id>

# Push image
docker push <image>:<tag>
```

**Container Operations:**
```bash
# List containers
docker ps              # running
docker ps -a           # all containers

# Run container
docker run -d --name <name> <image>
docker run -it <image> /bin/bash

# Start/Stop/Restart
docker start <container>
docker stop <container>
docker restart <container>

# Remove container
docker rm <container>

# View logs
docker logs <container>
docker logs -f <container>

# Enter container
docker exec -it <container> /bin/bash

# Inspect container
docker inspect <container>
```

**Docker Compose:**
```bash
docker compose up -d
docker compose down
docker compose ps
docker compose logs -f
```

### 4. Execute Command

Use the Bash tool to execute the constructed command directly.

### 5. Return Result

Return the command output to user. For long-running operations (like building images), you can:
- Show real-time output
- Prompt user to wait
- Report success/failure status

## Common Examples

| User Request | Execute Command |
|-------------|----------------|
| View running containers | `docker ps` |
| View all containers | `docker ps -a` |
| Stop container | `docker stop <name>` |
| Remove container | `docker rm <name>` |
| View images | `docker images` |
| Pull image | `docker pull nginx:latest` |
| Build image | `docker build -t myapp:latest .` |
| View logs | `docker logs -f <name>` |
| Enter container | `docker exec -it <name> /bin/bash` |

## Notes

1. **Security**: Avoid executing potentially unsafe commands (like `--privileged` mode)
2. **Data Safety**: Prompt user before deleting containers
3. **Image Sources**: Remind user to be careful about image sources
4. **Resource Limits**: Suggest using `--memory`, `--cpu-limit` to limit resources

## Error Handling

If command fails:
1. Interpret error message
2. Provide possible reasons
3. Give fix suggestions

Common errors:
- "No such container" → Wrong container name/ID, check `docker ps -a`
- "Conflict" → Resource already exists, use different name or remove first
- "Permission denied" → Need sudo or user not in docker group
