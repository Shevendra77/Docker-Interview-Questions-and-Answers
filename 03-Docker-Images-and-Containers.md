# Docker Images and Containers – Interview Questions and Answers

## 1. Docker Images – Basic Questions

### Q1. What is a Docker Image?

A Docker Image is a read-only template used to create Docker containers. It contains the application code, dependencies, libraries, configuration files, and other required components.

**Example:**
```bash
docker pull mysql
```
This command downloads the MySQL image from a Docker registry.

### Q2. How is a Docker Image created?

A Docker Image is commonly created using a `Dockerfile`.

We define instructions such as the base image, application dependencies, files to copy, and startup command. Then we use the `docker build` command.

**Example:**
```bash
docker build -t my-app .
```

### Q3. Is a Docker Image editable?

No. A Docker Image is read-only. When a container is created from an image, Docker adds a writable layer on top of the image.

### Q4. What are Docker Image Layers?

Docker Images are built using multiple layers. Each instruction in a Dockerfile can create a new layer.

Docker reuses unchanged layers during builds, which helps improve build performance and reduce storage usage.

### Q5. What is an Image Tag?

An image tag identifies a particular version or variation of an image.

**Example:**
```bash
docker pull mysql:8.0
```
Here, `8.0` is the image tag.

### Q6. What happens if we do not specify an image tag?

Docker uses the `latest` tag by default if no tag is specified.

However, `latest` does not necessarily mean the newest version. It is simply a tag that can point to a particular image version.

### Q7. What is the difference between Docker Image and Dockerfile?

- **Dockerfile:** Contains instructions to build an image.
- **Docker Image:** The built, read-only template used to create containers.

---

## 2. Docker Containers – Basic Questions

### Q8. What is a Docker Container?

A Docker Container is a running or stopped instance of a Docker Image. It provides an isolated environment in which an application and its dependencies can run.

**Example:**
```bash
docker run -d --name my-container nginx
```

### Q9. Can we create multiple containers from one image?

Yes. We can create multiple containers from the same Docker Image.

Each container has its own writable layer and isolated runtime environment.

### Q10. What is the writable layer in a container?

The writable layer is the top layer of a container where runtime changes are stored.

The underlying image layers remain read-only.

### Q11. What happens when we delete a container?

When we remove a container, its writable layer and container-specific data are removed.

However, the Docker Image remains available unless we explicitly remove it.

### Q12. Are Docker Containers permanent?

No. Containers are generally designed to be temporary and replaceable.

Important data should be stored using Docker Volumes or other persistent storage instead of relying only on the container's writable layer.

### Q13. Can a stopped container be restarted?

Yes. We can restart a stopped container using:

```bash
docker start my-container
```

### Q14. Can we run multiple applications inside one container?

Technically, yes. However, the recommended practice is to run one main application or service per container.

This makes containers easier to manage, scale, and troubleshoot.

---

## 3. Docker Image vs Container

### Q15. What is the difference between Docker Image and Container?

| Docker Image | Docker Container |
|---|---|
| Read-only template | Instance of an image |
| Used to create containers | Runs an application |
| Contains application and dependencies | Has a writable layer |
| Does not run by itself | Can be running or stopped |
| Can create multiple containers | Created from an image |

### Q16. Can we modify a Docker Container?

Yes. We can modify files inside a running container.

However, these changes are stored in its writable layer and are not automatically saved to the original image.

### Q17. Can we create an image from a container?

Yes. We can create an image from a container using the `docker commit` command.

**Example:**
```bash
docker commit my-container my-new-image:v1
```

However, using a Dockerfile is generally the recommended approach because it makes image creation repeatable and easier to maintain.

---

## 4. Important Docker Commands

### Q18. How do you list all Docker Images?

```bash
docker images
```

### Q19. How do you list running containers?

```bash
docker ps
```

### Q20. How do you list all containers, including stopped containers?

```bash
docker ps -a
```

### Q21. How do you remove a Docker Image?

```bash
docker rmi image-name
```

### Q22. How do you remove a Docker Container?

```bash
docker rm container-name
```

### Q23. How do you stop a running container?

```bash
docker stop container-name
```

### Q24. How do you start a stopped container?

```bash
docker start container-name
```

### Q25. How do you see container logs?

```bash
docker logs container-name
```

### Q26. How do you access a running container?

```bash
docker exec -it container-name bash
```

If Bash is unavailable, we can use:

```bash
docker exec -it container-name sh
```

---

## 5. Advanced Interview Questions

### Q27. What is the difference between `docker run` and `docker start`?

- `docker run` creates a new container from an image and starts it.
- `docker start` starts an existing stopped container.

### Q28. What is the difference between `docker stop` and `docker kill`?

- `docker stop` requests a graceful shutdown and allows the application time to stop.
- `docker kill` sends a termination signal immediately by default.

### Q29. What is a dangling Docker Image?

A dangling image is an untagged image that is not associated with a repository and tag.

We can list dangling images using:

```bash
docker images -f dangling=true
```

### Q30. What is Docker Image Caching?

Docker Image Caching means reusing previously built image layers when the relevant build instructions and their dependencies have not changed.

It helps reduce build time.

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Docker Image | Read-only template |
| Docker Container | Instance of an image |
| Image Layer | Read-only layer |
| Writable Layer | Stores container changes |
| Image Tag | Identifies an image version or variation |
| Dockerfile | Instructions to build an image |
| `docker run` | Creates and starts a container |
| `docker start` | Starts an existing container |
| `docker stop` | Gracefully stops a container |
| `docker rm` | Removes a container |
| `docker rmi` | Removes an image |

## Important Commands

```bash
# Download an image
docker pull nginx

# List images
docker images

# Create and start a container
docker run -d --name my-nginx nginx

# List running containers
docker ps

# List all containers
docker ps -a

# Stop a container
docker stop my-nginx

# Start a container
docker start my-nginx

# View container logs
docker logs my-nginx

# Remove a container
docker rm my-nginx

# Remove an image
docker rmi nginx
```

## Interview Preparation Tip

Focus especially on these questions:

1. What is a Docker Image?
2. What is a Docker Container?
3. Difference between Image and Container?
4. What are Docker Image Layers?
5. What is a writable layer?
6. Can multiple containers use the same image?
7. Difference between `docker run` and `docker start`?
8. What happens when a container is deleted?

**Next Topic:** Dockerfile Interview Questions