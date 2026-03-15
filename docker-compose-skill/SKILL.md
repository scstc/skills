---
name: docker-compose-commands
description: Docker Compose operation tool. Manages multi-container Docker applications with docker compose commands. Automatically triggers when user mentions docker-compose, docker compose, compose, multi-container, or wants to manage services defined in docker-compose.yml. Use this skill whenever the user wants to start, stop, build, scale, or manage multi-container applications.
---

# Docker Compose Commands Skill

## Overview

This skill helps users execute Docker Compose commands to manage multi-container applications. Docker Compose is used to define and run multi-container Docker applications using a `docker-compose.yml` or `compose.yml` file.

## Usage Scenarios

When user requests:
- "Start my docker compose services"
- "Stop all containers"
- "View logs of the web service"
- "Scale the api service to 3 replicas"
- "Rebuild the containers"
- "Check which services are running"
- "Run a command in a container"
- "Validate my compose file"

## Execution Flow

### 1. Pre-check: Verify Docker Compose Installation

Before executing any Docker Compose command, verify that Docker Compose is installed and accessible. Check for **both** versions:

```bash
# Try Docker Compose v2 first (recommended)
docker compose version

# If v2 not available, try v1
docker-compose --version
```

If neither command works (docker compose not found or not installed):
1. Inform the user that Docker Compose is required but not installed
2. Provide installation instructions:
   - **Windows/macOS**: Install Docker Desktop from https://www.docker.com/products/docker-desktop (includes Docker Compose v2)
   - **Linux**: Docker Compose is usually included with Docker, or install via:
     - `sudo apt-get install docker-compose-plugin` (Ubuntu 22.04+)
     - `sudo apt-get install docker-compose` (older Ubuntu)
     - `sudo yum install docker-compose` (CentOS/RHEL)
3. Ask user to install Docker Compose and try again
4. Do NOT proceed with Docker Compose commands until installation is confirmed

**Important**: Once you determine which version is available (v2 uses `docker compose`, v1 uses `docker-compose`), use that version consistently for all commands in this session.

### 2. Analyze User Request

Understand what operation the user wants:
- Start services? → Use `docker compose up`
- Stop services? → Use `docker compose down`
- View status? → Use `docker compose ps`
- View logs? → Use `docker compose logs`
- Rebuild? → Use `docker compose build`
- Scale? → Use `docker compose up --scale`
- Execute command? → Use `docker compose exec`
- Validate config? → Use `docker compose config`

Also determine:
- Which compose file to use? (default: `docker-compose.yml` or `compose.yml`)
- Which services to target? (all or specific service)
- Which compose command to use? (see below)

### Command Version Note

Docker Compose has two versions:
- **v2 (recommended)**: `docker compose` (subcommand of docker CLI)
- **v1 (legacy)**: `docker-compose` (standalone command)

All commands in this skill are shown using v2 syntax (`docker compose`). If the user only has v1 installed, replace `docker compose` with `docker-compose` in all commands. The pre-check step will determine which version is available.

### 3. Build Command

Construct the correct command based on operation type:

**Service Operations:**
```bash
# Start services (detached mode)
docker compose up -d

# Start specific services
docker compose up -d web db

# Start with custom compose file
docker compose -f docker-compose.prod.yml up -d

# Start with multiple compose files
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Stop and remove containers, networks
docker compose down

# Stop and remove containers, networks, and images
docker compose down --rmi all

# Stop and remove containers, networks, volumes
docker compose down -v

# Stop and remove anonymous volumes
docker compose down --volumes

# Start stopped services
docker compose start

# Stop running services
docker compose stop

# Restart services
docker compose restart

# List services and their status
docker compose ps
docker compose ls

# List service names only
docker compose config --services
```

**Building Images:**
```bash
# Build images defined in compose file
docker compose build

# Build without cache
docker compose build --no-cache

# Build specific service
docker compose build web

# Pull images defined in compose file
docker compose pull

# Pull with parallel downloads
docker compose pull --parallel

# Pull specific image
docker compose pull web

# Build and start services
docker compose up --build
docker compose up -d --build
```

**Logs:**
```bash
# View logs (all services)
docker compose logs

# Follow logs in real-time
docker compose logs -f

# Follow logs for specific service
docker compose logs -f web

# View last N lines
docker compose logs --tail=100

# Include timestamps
docker compose logs -t

# Logs for specific service
docker compose logs web
docker compose logs --tail=50 web
```

**Scaling:**
```bash
# Scale service to N replicas (requires load balancer for multiple instances)
docker compose up -d --scale web=3

# Note: For proper load balancing, use a proxy like nginx or traefik in your compose file
```

**Executing Commands:**
```bash
# Execute command in running service
docker compose exec web ls
docker compose exec web /bin/sh

# Execute with interactive terminal
docker compose exec -it web /bin/bash

# Run one-off command (creates new container)
docker compose run --rm web python manage.py migrate

# Run with specific service dependency
docker compose run --rm web python manage.py migrate db
```

**Volumes:**
```bash
# List volumes
docker compose volume ls

# Create volume
docker compose volume create mydata

# Remove anonymous volumes
docker compose down -v

# Inspect volume
docker compose volume inspect mydata
```

**Networks:**
```bash
# List networks
docker compose network ls

# Inspect network
docker compose network inspect <network-name>
```

**Configuration:**
```bash
# Validate and view merged configuration
docker compose config

# View services only
docker compose config --services

# View services with dependencies
docker compose config --volumes
```

**Port Mapping:**
```bash
# Check port mapping for a service
docker compose port web 80
```

**Health Checks:**
```bash
# Check health status (if defined in compose)
docker compose ps --format json
```

**Remove Images:**
```bash
# Remove images created by compose
docker compose down --rmi local

# Remove all images
docker compose down --rmi all
```

### 4. Find Compose File

Docker Compose looks for files in this order:
1. `compose.yml`
2. `docker-compose.yml`
3. `docker-compose.yaml`

Use `-f` flag to specify custom file:
```bash
docker compose -f docker-compose.dev.yml up -d
```

### 5. Execute Command

Use the Bash tool to execute the constructed command directly.

### 6. Return Result

Return the command output to user. For long-running operations (like starting services or building), you can:
- Show real-time output
- Prompt user to wait
- Report success/failure status

## Common Examples

> **Note**: These examples use `docker compose` (v2). If using v1, replace with `docker-compose`.

| User Request | Execute Command |
|-------------|----------------|
| Start all services | `docker compose up -d` |
| Stop all services | `docker compose down` |
| View running services | `docker compose ps` |
| View logs | `docker compose logs -f` |
| Rebuild and start | `docker compose up -d --build` |
| Stop and remove volumes | `docker compose down -v` |
| Scale service | `docker compose up -d --scale web=3` |
| Exec into service | `docker compose exec web sh` |
| Pull latest images | `docker compose pull` |
| Validate config | `docker compose config` |
| Use custom compose file | `docker compose -f docker-compose.prod.yml up -d` |
| View last 100 lines of logs | `docker compose logs --tail=100` |
| Run one-off command | `docker compose run --rm web python manage.py migrate` |

**Version Compatibility**:
- v2: `docker compose up -d`
- v1: `docker-compose up -d`

## Service Dependencies

When starting services, Docker Compose respects the `depends_on` directive and starts services in the correct order. When stopping, it stops in reverse order.

## Notes

1. **Working Directory**: Compose looks for files in current directory. Use `-f` for custom paths.
2. **Service Names**: Defined in compose file's `services:` section, not container names.
3. **Detached Mode**: Always use `-d` for starting services to run in background.
4. **Data Safety**: Prompt user before deleting volumes (`-v`) or images (`--rmi`).
5. **Port Conflicts**: If port is already in use, you'll get an error. Check with `docker compose ps` or modify the port in compose file.
6. **Environment Variables**: Compose uses `.env` file in the same directory as the compose file.

## Error Handling

If command fails:
1. Interpret error message
2. Provide possible reasons
3. Give fix suggestions

Common errors:
- "No such file or directory" → Compose file not found, check `-f` flag or path
- "Service not found" → Service name doesn't exist in compose file
- "Port is already allocated" → Port conflict, either stop other container or change port in compose
- "Permission denied" → Need sudo or user not in docker group
- "network not found" → Network may have been removed, run `docker compose up` again
- "docker: 'compose' is not a docker command" → Using v2 syntax but only v1 is installed, try `docker-compose` instead
- "docker-compose: command not found" → Using v1 syntax but only v2 is installed, try `docker compose` instead
