# 🐳 Scenario-Based Docker – Interview Questions and Answers

## 📘 1. Container and Image Scenarios

### ❓ Q1. Your Docker container stops immediately after starting. How will you troubleshoot it?

A container exits when its main process (the `CMD` or `ENTRYPOINT`) finishes or crashes, so I start by finding out why.

First, I will check all containers:

```bash
docker ps -a
```

Then I will check the container logs:

```bash
docker logs container_name
```

Next, I will check the exit code:

```bash
docker inspect container_name --format '{{.State.ExitCode}}'
```

- `0` means the process finished normally (for example, it had nothing long-running to do).
- `1` usually means an application error.
- `137` usually means the container was killed, often because it ran out of memory (OOM).

To debug interactively, I can start a shell in the image and run the command manually:

```bash
docker run -it --entrypoint sh myimage
```

Then I will fix the application or configuration issue.

### ❓ Q2. You deleted a container, but you need to run it again. What will you do?

If the Docker image is still available, I can create a new container using that image.

```bash
docker run -d --name mycontainer nginx
```

A container can be recreated from its image, but data stored only inside the deleted container may be lost.

### ❓ Q3. Your Docker image size is very large. How will you reduce it?

I will:

- Use a smaller base image (for example, `alpine` or `-slim` variants).
- Use multi-stage builds.
- Remove unnecessary dependencies.
- Use a `.dockerignore` file.
- Avoid unnecessary files in the final image.
- Combine related `RUN` commands and clean package caches in the same layer.

### ❓ Q4. You updated your application, but Docker is still using the old image. What will you do?

I will rebuild the image:

```bash
docker build --no-cache -t myapp:latest .
```

Rebuilding alone is not enough, because a running container keeps using the old image. I must also recreate the container.

With plain Docker:

```bash
docker stop myapp && docker rm myapp
docker run -d --name myapp myapp:latest
```

With Docker Compose, one command rebuilds and recreates:

```bash
docker compose up -d --build
```

---

## 📘 2. Data and Networking Scenarios

### ❓ Q5. You deleted a container, but you need its database data. How can you prevent data loss?

I will use Docker volumes to persist database data outside the container's writable layer.

Example:

```bash
docker run -d \
  --name mysql-container \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:8
```

The named volume keeps the database data even if the container is removed.

### ❓ Q6. Two containers need to communicate with each other. How will you configure networking?

I will create a user-defined bridge network and connect both containers to it.

```bash
docker network create mynetwork
```

Then run containers on the same network:

```bash
docker run -d --name app --network mynetwork nginx
docker run -d --name db --network mynetwork mysql:8
```

Containers can communicate using their container names as hostnames. This automatic name resolution works on user-defined networks, but not on the default bridge network.

### ❓ Q7. Your application is running inside a container, but you cannot access it from your browser. What will you check?

I will check:

1. Whether the container is running.
2. Whether the application is listening on the correct port.
3. Whether the application listens on `0.0.0.0` inside the container, not only `127.0.0.1`. This is a very common cause.
4. Whether port mapping is configured.
5. Whether firewall or network settings are blocking access.

Example:

```bash
docker run -d -p 8080:80 nginx
```

Now I can access the application through `http://localhost:8080`.

For a Spring Boot app, the default binding is already all interfaces, but many Node.js, Flask, or custom apps bind to `localhost` by default and need to be configured to bind to `0.0.0.0`.

---

## 📘 3. Docker Compose and Application Scenarios

### ❓ Q8. Your Spring Boot application depends on MySQL. How will you run both services together?

I will use Docker Compose to define both services in a `compose.yaml` file.

Example:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mysql-data:
```

Then I will start both services using:

```bash
docker compose up -d
```

A plain `depends_on` only controls start order and does not guarantee that MySQL is ready to accept connections. Adding a `healthcheck` on the database and `condition: service_healthy` on the app makes the app wait until MySQL is actually ready.

### ❓ Q9. Your application container cannot connect to the MySQL container. What will you check?

I will check:

- Both containers are on the same Docker network.
- MySQL container is running and ready.
- Database credentials are correct.
- Spring Boot uses the MySQL service name as the hostname, not `localhost`.

For example, the database URL can be:

```properties
spring.datasource.url=jdbc:mysql://db:3306/mydb
```

Here, `db` is the Docker Compose service name.

### ❓ Q10. You want to restart all services defined in Docker Compose. Which command will you use?

I will use:

```bash
docker compose restart
```

It restarts the services without removing their containers.

Note that `restart` does **not** apply changes made to the compose file or to the image. To apply those changes, I will use:

```bash
docker compose up -d
```

---

## 📘 4. Performance and Security Scenarios

### ❓ Q11. A container is consuming too much memory. How will you control it?

I will set a memory limit while running the container.

```bash
docker run --memory="512m" nginx
```

I can also limit CPU usage:

```bash
docker run --memory="512m" --cpus="1.5" nginx
```

I can monitor its resource usage using:

```bash
docker stats
```

If a container exceeds its memory limit, Docker's OOM killer terminates it (exit code `137`), so the limit should be set based on the application's real needs.

### ❓ Q12. Your application requires database passwords. Where should you store them?

I should not hardcode passwords inside the Dockerfile or source code.

Environment variables are simple, but they are visible through `docker inspect` and may leak into logs, so they are the weaker option. A better approach is a secrets mechanism:

- Docker secrets in Docker Swarm.
- File-based secrets in Docker Compose (mounted at `/run/secrets/...`).
- An external secrets manager such as HashiCorp Vault or a cloud provider's secrets service.

### ❓ Q13. You want a container to restart automatically after a failure. What will you do?

I will configure a restart policy.

```bash
docker run -d --restart=on-failure nginx
```

The available policies are:

| Policy | Behavior |
|---|---|
| `no` | Never restart (default). |
| `on-failure` | Restart only when the container exits with a non-zero code. |
| `unless-stopped` | Always restart, except when manually stopped. |
| `always` | Always restart, including after a Docker daemon restart. |

---

## 📘 5. Important Troubleshooting Scenarios

### ❓ Q14. Docker says the container name is already in use. How will you fix it?

I will check existing containers:

```bash
docker ps -a
```

Then I can remove the old container:

```bash
docker rm container_name
```

Or I can use a different name for the new container.

### ❓ Q15. Your Docker system is using too much disk space. How will you clean it?

I will check Docker disk usage:

```bash
docker system df
```

Then remove unused Docker resources:

```bash
docker system prune
```

By default, `prune` removes stopped containers, unused networks, dangling images, and build cache. It does **not** remove volumes or unused tagged images.

For deeper cleanup I can use:

```bash
docker system prune -a            # also removes all unused images
docker volume prune               # removes unused volumes
```

I will review what is unused before deleting anything, because removing volumes can permanently delete data.

---

## ⚡ Quick Revision

| Scenario | Solution |
|---|---|
| Container stops | Check `docker logs` and the exit code |
| Recreate container | Use the existing image |
| Large image size | Multi-stage build, smaller base image |
| Old application image | Rebuild the image and recreate the container |
| Database data loss | Use Docker volumes |
| Container communication | Use a user-defined Docker network |
| Browser cannot access app | Check port mapping and `0.0.0.0` binding |
| Run multiple services | Use Docker Compose |
| Spring Boot cannot connect to MySQL | Check network and service hostname |
| MySQL not ready at startup | Use `healthcheck` with `service_healthy` |
| High memory usage | Set `--memory` and `--cpus` limits |
| Secure passwords | Use secrets, not plain environment variables |
| Automatic restart | Configure restart policy |
| Disk space issue | Use `docker system df` and prune commands |

## ⭐ Most Important Interview Questions

1. What will you do if a container stops immediately?
2. How will you reduce Docker image size?
3. How can you prevent database data loss?
4. How do two Docker containers communicate?
5. How will you expose a container application to a browser?
6. How will you run Spring Boot and MySQL together?
7. What will you do if Spring Boot cannot connect to MySQL?
8. How will you limit container memory?
9. How will you troubleshoot a container?
10. How will you clean unused Docker resources?

➡️ **Next Topic:** Docker with Java Spring Boot – Interview Questions and Answers