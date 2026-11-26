# 🐳 Docker Commands – Interview Questions and Answers

### ❓ Q1. How do you check the Docker version?

```bash
docker --version
```

It displays the installed Docker version.

### ❓ Q2. How do you download a Docker image?

```bash
docker pull nginx
```

It downloads the Nginx image from a Docker registry.

### ❓ Q3. How do you list Docker images?

```bash
docker images
```

It displays all locally available Docker images.

### ❓ Q4. How do you create and run a container?

```bash
docker run -d -p 8080:80 --name my-nginx nginx
```

It creates and starts a container in detached mode.

### ❓ Q5. How do you list running containers?

```bash
docker ps
```

To list all containers, including stopped containers:

```bash
docker ps -a
```

### ❓ Q6. What is the difference between `docker stop` and `docker kill`?

- `docker stop`: Gracefully stops a container.
- `docker kill`: Immediately sends a termination signal by default.

### ❓ Q7. How do you access a running container?

```bash
docker exec -it my-nginx sh
```

It opens an interactive shell inside the container.

### ❓ Q8. How do you check container logs?

```bash
docker logs my-nginx
```

It displays the container's logs.

### ❓ Q9. What is the difference between `docker rm` and `docker rmi`?

- `docker rm`: Removes a container.
- `docker rmi`: Removes an image.

### ❓ Q10. How do you remove unused Docker resources?

```bash
docker system prune
```

It removes unused containers, networks, dangling images, and build cache.

> [!WARNING]
> Review the command options before using it because cleanup can remove resources you may want to keep.

---

## ⚡ Quick Revision

| Command | Purpose |
|---|---|
| `docker pull` | Download image |
| `docker images` | List images |
| `docker run` | Create and start container |
| `docker ps` | List running containers |
| `docker stop` | Stop container |
| `docker start` | Start existing container |
| `docker exec` | Execute command inside container |
| `docker logs` | View container logs |
| `docker rm` | Remove container |
| `docker rmi` | Remove image |