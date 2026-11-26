# ☕ Docker with Java Spring Boot – Interview Questions and Answers

## 📘 1. Docker and Spring Boot Fundamentals

### ❓ Q1. Why do we use Docker with Spring Boot?

We use Docker to package a Spring Boot application along with its runtime environment and dependencies.

It makes the application easier to run consistently across development, testing, and production environments, and it simplifies deployment to CI/CD pipelines, Kubernetes, and cloud platforms.

### ❓ Q2. How can you Dockerize a Spring Boot application?

We can Dockerize a Spring Boot application by:

1. Creating a Spring Boot JAR file.
2. Writing a Dockerfile.
3. Building a Docker image.
4. Running a container from that image.

### ❓ Q3. What is the role of a JAR file in Dockerizing Spring Boot?

A Spring Boot JAR file is an executable "fat JAR" that contains the compiled application and its dependencies, along with an embedded server such as Tomcat.

We copy this JAR file into the Docker image and execute it using Java. No separate application server is needed.

### ❓ Q4. Which base image can you use for a Spring Boot application?

We can use an official Java runtime image, such as Eclipse Temurin.

Example:

```dockerfile
FROM eclipse-temurin:21-jre
```

It provides the Java runtime required to execute the Spring Boot application.

Good practices:

- Use a **JRE** image for running the app. A **JDK** image is only needed for building.
- Pin a specific version tag instead of `latest`.
- Consider `-alpine` or other slim variants to reduce image size.

---

## 📘 2. Dockerfile for Spring Boot

### ❓ Q5. How do you write a Dockerfile for a Spring Boot application?

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

This Dockerfile creates an image and runs the Spring Boot application on port 8080.

Note that `EXPOSE` only documents the port. The port is actually published to the host using `-p` or `ports:`.

### ❓ Q6. How do you build a Spring Boot JAR file using Maven?

We use:

```bash
mvn clean package
```

It cleans the previous build and packages the application into a JAR file inside the `target` directory.

Useful variations:

```bash
./mvnw clean package -DskipTests     # Maven Wrapper, skipping tests
./gradlew bootJar                    # Gradle equivalent
```

### ❓ Q7. How do you build a Docker image for Spring Boot?

We use:

```bash
docker build -t springboot-app .
```

It builds a Docker image named `springboot-app` using the Dockerfile in the current directory. We can add a version tag, such as `springboot-app:1.0`.

### ❓ Q8. How do you run a Spring Boot Docker container?

We use:

```bash
docker run -d -p 8080:8080 --name spring-app springboot-app
```

It starts the Spring Boot container in detached mode and maps port 8080.

---

## 📘 3. Spring Boot with MySQL and Docker Compose

### ❓ Q9. How do you run Spring Boot and MySQL together using Docker Compose?

We can define both services inside a `compose.yaml` file.

Example:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/mydb
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root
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

Then start the services:

```bash
docker compose up -d
```

### ❓ Q10. How does Spring Boot connect to MySQL inside Docker Compose?

Spring Boot connects to MySQL using the database service name as the hostname.

Example:

```properties
spring.datasource.url=jdbc:mysql://db:3306/mydb
spring.datasource.username=root
spring.datasource.password=root
```

Here, `db` is the MySQL service name in Docker Compose.

Instead of hardcoding values in `application.properties`, it is better to override them with environment variables in Compose. Spring Boot maps `SPRING_DATASOURCE_URL` to `spring.datasource.url` automatically. This keeps one image usable in every environment. For real deployments, use a dedicated database user instead of `root`, and store the password in a secret.

### ❓ Q11. Why should we not use localhost for MySQL connection inside a Spring Boot container?

Inside a container, `localhost` refers to that same container.

Therefore, Spring Boot should use the MySQL service name, such as `db`, to connect to the MySQL container over the Docker network.

### ❓ Q12. Does depends_on guarantee that MySQL is ready before Spring Boot starts?

No. A plain `depends_on` controls the startup order, but it does not guarantee that MySQL is ready to accept connections.

The fix is to add a health check to the database and use a readiness condition:

```yaml
db:
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
    interval: 10s
    retries: 5

app:
  depends_on:
    db:
      condition: service_healthy
```

The application can also use connection retry settings so it tolerates a slow database start.

---

## 📘 4. Deployment and Troubleshooting

### ❓ Q13. How do you check Spring Boot container logs?

We use:

```bash
docker logs spring-app
```

It displays application logs and helps troubleshoot errors. We can add `-f` to follow logs live, or `--tail 100` to see only the last 100 lines.

### ❓ Q14. How do you rebuild a Spring Boot Docker image after code changes?

First, rebuild the JAR:

```bash
mvn clean package
```

Then rebuild the Docker image:

```bash
docker build -t springboot-app .
```

Finally, recreate the container using the updated image. A running container does not pick up the new image automatically:

```bash
docker stop spring-app && docker rm spring-app
docker run -d -p 8080:8080 --name spring-app springboot-app
```

With Docker Compose, one command does the rebuild and recreate:

```bash
docker compose up -d --build
```

### ❓ Q15. What happens if the Spring Boot application runs on port 8080 but Docker maps port 9090?

If we use:

```bash
docker run -d -p 9090:8080 springboot-app
```

The application runs on port 8080 inside the container and is accessible through port 9090 on the host machine.

The format is `-p HOST_PORT:CONTAINER_PORT`. The container port must match the port the application actually listens on (`server.port`).

---

## 📘 5. Production Best Practices

### ❓ Q16. How do you use a multi-stage build for Spring Boot?

A multi-stage build compiles the application in one stage and copies only the JAR into a small runtime image. This removes the need to build the JAR on the host and keeps Maven and the JDK out of the final image.

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Copying `pom.xml` and downloading dependencies first also lets Docker cache the dependency layer, so rebuilds are faster when only source code changes.

### ❓ Q17. How do you run a Spring Boot container as a non-root user?

By default, containers run as root, which is a security risk. We create and switch to a limited user:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN groupadd -r spring && useradd -r -g spring spring
COPY target/*.jar app.jar
USER spring
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### ❓ Q18. How does the JVM behave with memory limits inside a container?

Modern JVMs are container-aware and read the container's memory limit. By default, the JVM uses about 25% of the container memory as its maximum heap, which is often too low.

We can control this with:

```bash
docker run -d -m 512m \
  -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75" \
  springboot-app
```

If the process exceeds the container memory limit, Docker kills it with exit code `137` (OOM). Leave room for non-heap memory such as metaspace and thread stacks.

### ❓ Q19. How can you check the health of a Spring Boot container?

We can add Spring Boot Actuator and expose the health endpoint:

```
http://localhost:8080/actuator/health
```

This endpoint can be used in a Docker `HEALTHCHECK`, in Compose health checks, or as a Kubernetes probe. The image must contain a tool such as `curl` for command-based checks. Exposing only the health endpoint publicly is a good security practice.

### ❓ Q20. How can you create a Docker image without writing a Dockerfile?

Spring Boot supports Cloud Native Buildpacks:

```bash
mvn spring-boot:build-image
```

It builds an optimized, layered OCI image automatically. A Dockerfile gives more control, while buildpacks give convenience and good defaults.

---

## ⚡ Quick Revision

| Concept                 | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| Docker with Spring Boot | Packages the application                     |
| JAR File                | Contains the executable application          |
| Base Image              | Provides Java runtime (use JRE, pin version) |
| Dockerfile              | Defines image creation instructions          |
| Multi-stage build       | Builds the JAR and keeps the image small     |
| `mvn clean package`     | Builds the JAR file                          |
| `docker build`          | Creates Docker image                         |
| `docker run`            | Starts a container                           |
| Docker Compose          | Runs multiple services                       |
| Service Name            | Enables container-to-container communication |
| `depends_on`            | Controls startup order only                  |
| `service_healthy`       | Waits until the database is actually ready   |
| `USER` instruction      | Runs the app as non-root                     |
| `MaxRAMPercentage`      | Tunes JVM heap inside containers             |
| Docker Logs             | Helps troubleshoot application errors        |
| Port Mapping            | Exposes container ports                      |

## ⭐ Most Important Interview Questions

1. Why do we use Docker with Spring Boot?
2. How do you Dockerize a Spring Boot application?
3. What is the role of a JAR file?
4. How do you write a Dockerfile for Spring Boot?
5. How do you build a Docker image?
6. How do you run a Spring Boot container?
7. How do Spring Boot and MySQL communicate in Docker Compose?
8. Why should we not use localhost for MySQL inside a container?
9. Does `depends_on` guarantee database readiness?
10. How do you rebuild and deploy an updated application?
11. How do you use a multi-stage build for Spring Boot?
12. How does the JVM handle memory limits in a container?

➡️ **Next Topic:** Frequently Asked Docker Interview Questions and Answers