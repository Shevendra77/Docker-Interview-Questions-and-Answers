# 🐳 Docker Compose – Interview Questions and Answers

## 📘 1. Docker Compose Fundamentals

### ❓ Q1. What is Docker Compose?

Docker Compose is a tool used to define and manage multi-container Docker applications using a YAML configuration file.

### ❓ Q2. Why do we use Docker Compose?

We use Docker Compose to manage multiple containers together.

Suppose your Spring Boot application uses:
- Spring Boot application
- MySQL database
- Redis cache
- Kafka message broker 

Without Docker Compose, you need to create and run each container separately.

With Docker Compose, you define all services in one YAML file and start them together.

### ❓ Q3. What is a Docker Compose file?

A Docker Compose file is a YAML file used to define application services, networks, volumes, and configurations.

The default filename is `compose.yaml`.

### ❓ Q4. What is the difference between Docker and Docker Compose?

| Docker | Docker Compose |
|---|---|
| Platform for building and running containers | Tool for managing multi-container applications |
| Uses individual Docker commands | Uses a YAML configuration file |
| Runs containers individually | Manages multiple services together |

### ❓ Q5. What are the main components of a Docker Compose file?

The main components are:

- `services`: Defines application containers.
- `volumes`: Defines persistent storage.
- `networks`: Defines container networks.
- `configs`: Defines configuration data.
- `secrets`: Defines sensitive information for supported deployments.

---

## 🧩 2. Important Docker Compose Commands

### ❓ Q6. How do you start services using Docker Compose?

```bash
docker compose up
```

It creates and starts the services defined in the Compose file.

### ❓ Q7. How do you start services in detached mode?

```bash
docker compose up -d
```

It starts services in the background.

### ❓ Q8. How do you stop and remove Compose services?

```bash
docker compose down
```

It stops and removes containers and networks created by the Compose application.

### ❓ Q9. How do you list running Compose services?

```bash
docker compose ps
```

It displays the status of services in the Compose project.

### ❓ Q10. How do you check Docker Compose logs?

```bash
docker compose logs
```

It displays logs from the Compose services.

### ❓ Q11. How do you rebuild Docker Compose services?

```bash
docker compose build
```

It builds or rebuilds the images defined in the Compose file.

---

## 🔧 3. Docker Compose YAML Configuration

### ❓ Q12. What is the purpose of the `services` section?

The `services` section defines the containers required by an application.

💡 **Example:**

```yaml
services:
  app:
    image: nginx
```

### ❓ Q13. What is the purpose of `ports` in Docker Compose?

The `ports` option maps a host port to a container port.

💡 **Example:**

```yaml
services:
  app:
    image: nginx
    ports:
      - "8080:80"
```

It maps host port `8080` to container port `80`.

### ❓ Q14. What is the purpose of `volumes` in Docker Compose?

The `volumes` option is used to persist and share data between containers and the host.

💡 **Example:**

```yaml
services:
  database:
    image: mysql:8
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

### ❓ Q15. What is the purpose of `environment` in Docker Compose?

The `environment` option sets environment variables inside a container.

💡 **Example:**

```yaml
services:
  app:
    image: my-app
    environment:
      SPRING_PROFILES_ACTIVE: prod
```

### ❓ Q16. What is the purpose of `depends_on`?

`depends_on` defines service startup and shutdown dependencies.

💡 **Example:**

```yaml
services:
  app:
    image: my-app
    depends_on:
      - database

  database:
    image: mysql:8
```

> [!NOTE]
> By default, it controls startup order, but does not necessarily wait until the database is ready.

---

## 🚀 4. Docker Compose – Important Differences

### ❓ Q17. What is the difference between `docker compose up` and `docker compose down`?

| `docker compose up` | `docker compose down` |
|---|---|
| Creates and starts services | Stops and removes services |
| Creates required networks | Removes Compose-created networks |
| Can build images when needed | Does not normally remove images or named volumes |

### ❓ Q18. What is the difference between `docker compose stop` and `docker compose down`?

- `docker compose stop`: Stops running containers without removing them.
- `docker compose down`: Stops and removes containers and networks.

### ❓ Q19. What is the difference between `build` and `image` in Docker Compose?

- `build`: Specifies how to build an image using a Dockerfile.
- `image`: Specifies the image to use for a service.

---

## 🧪 5. Practical Docker Compose – Spring Boot and MySQL

### ❓ Q20. How do you use Docker Compose for a Spring Boot application with MySQL?

We can define both services in a single Compose file.

💡 **Example:**

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - database

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

Start the application:

```bash
docker compose up -d
```

Stop and remove the services:

```bash
docker compose down
```

The named volume preserves database data after the containers are removed.

---

## ⚡ Quick Revision

| Command | Purpose |
|---|---|
| `docker compose up` | Start services |
| `docker compose up -d` | Start services in background |
| `docker compose down` | Stop and remove services |
| `docker compose stop` | Stop services |
| `docker compose start` | Start existing services |
| `docker compose ps` | List services |
| `docker compose logs` | View service logs |
| `docker compose build` | Build service images |
| `docker compose restart` | Restart services |

## ⭐ Most Important Interview Questions

1. What is Docker Compose?
2. Why do we use Docker Compose?
3. What is a Docker Compose file?
4. What are the main components of a Compose file?
5. What is the difference between Docker and Docker Compose?
6. What is the difference between `up` and `down`?
7. What is the purpose of `depends_on`?
8. How do you configure volumes in Docker Compose?
9. How do you configure environment variables?
10. How do you run a Spring Boot application with MySQL using Docker Compose?

---

➡️ **Next Topic:** Docker Registry and Docker Hub – Interview Questions and Answers