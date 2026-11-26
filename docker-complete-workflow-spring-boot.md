# 🐳 Docker Complete Workflow – Spring Boot Application

## 1. Create Dockerfile

Create a file named `Dockerfile` in the root directory of your Spring Boot project.

```dockerfile
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Explanation:**

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base Docker image |
| `WORKDIR` | Sets the working directory inside the container |
| `COPY` | Copies the JAR file into the image |
| `EXPOSE` | Documents the application port (does not publish it) |
| `ENTRYPOINT` | Defines the command to start the application |

**Notes:**

- A **JRE** image is enough to run the application. A JDK image (`-jdk-`) is only needed to compile, and it makes the image larger.
- `COPY target/*.jar` fails if more than one JAR matches, so keep only the executable JAR in `target`.
- Create a `.dockerignore` file (for example with `.git`, `.idea`, `*.log`) to keep the build context small.

## 2. Generate Spring Boot JAR

```bash
mvn clean package
```

Generates the executable JAR file inside the `target` directory. This must be done **before** `docker build`, because the Dockerfile copies the JAR.

Example:

```text
target/InstituteResourcePlanner-0.0.1-SNAPSHOT.jar
```

To skip tests during packaging:

```bash
mvn clean package -DskipTests
```

## 3. Build Docker Image

```bash
docker build -t institute-resource-planner .
```

Creates a Docker image using the Dockerfile.

- `docker build` – Builds an image.
- `-t` – Assigns a name/tag.
- `.` – Specifies the current directory as the build context.

## 4. Verify Docker Image

```bash
docker images
```

Displays all locally available Docker images.

## 5. Run Docker Container

```bash
docker run -d -p 8080:8080 --name institute-container institute-resource-planner
```

- `-d` – Runs the container in the background.
- `-p` – Maps host port to container port (`HOST:CONTAINER`).
- `--name` – Assigns a container name.

If port 8080 is already in use on your machine, use a different host port, for example `-p 9090:8080`.

## 6. Verify Running Container

```bash
docker ps
```

Displays currently running containers.

```bash
docker ps -a
```

Displays all containers, including stopped containers.

Then open `http://localhost:8080` in the browser to test the application.

## 7. Check Container Logs

```bash
docker logs institute-container
```

Displays application logs from the container.

Useful options:

```bash
docker logs -f institute-container          # follow logs live
docker logs --tail 100 institute-container  # last 100 lines
```

## 8. Login to Docker Hub

```bash
docker login
```

Authenticates your Docker account so you can upload images.

Docker Hub: https://hub.docker.com/

For better security, use a Docker Hub **access token** instead of your account password. For scripts and CI, pass it through standard input:

```bash
echo "$DOCKER_TOKEN" | docker login -u YOUR_USERNAME --password-stdin
```

## 9. Create Docker Hub Repository

Create a repository on Docker Hub.

Example:

```text
Repository Name: institute-resource-planner
Visibility: Public
```

Creating the repository in advance is optional. Docker Hub can create it automatically on your first push, but creating it yourself lets you choose public or private visibility.

## 10. Tag Docker Image

```bash
docker tag institute-resource-planner YOUR_USERNAME/institute-resource-planner:latest
```

Assigns a Docker Hub repository name and tag to the existing local image.

It is good practice to add a version tag as well, so you can roll back later:

```bash
docker tag institute-resource-planner YOUR_USERNAME/institute-resource-planner:1.0.0
```

## 11. Push Docker Image to Docker Hub

```bash
docker push YOUR_USERNAME/institute-resource-planner:latest
```

Uploads the Docker image to Docker Hub.

Push the version tag too:

```bash
docker push YOUR_USERNAME/institute-resource-planner:1.0.0
```

## 12. Pull Docker Image from Docker Hub

```bash
docker pull YOUR_USERNAME/institute-resource-planner:latest
```

Downloads the image from Docker Hub to another machine.

## 13. Run Container from Downloaded Image

```bash
docker run -d -p 8081:8080 --name institute-container-2 YOUR_USERNAME/institute-resource-planner:latest
```

Creates and starts a container using the downloaded image.

`docker run` also pulls the image automatically if it is not available locally, so a separate `docker pull` is optional.

## 14. Stop Container

```bash
docker stop institute-container
```

Stops a running container. Docker first sends a graceful shutdown signal (`SIGTERM`), and forcefully kills the container if it does not stop within 10 seconds.

## 15. Start Container

```bash
docker start institute-container
```

Starts an existing stopped container.

## 16. Remove Container

```bash
docker rm institute-container
```

Removes a stopped container. To remove a running container in one step, use `docker rm -f institute-container`.

## 17. Remove Docker Image

```bash
docker rmi institute-resource-planner
```

Removes a local Docker image. It fails if any container, even a stopped one, still uses the image, so remove those containers first.

## 18. Update the Application After Code Changes

A running container does not update itself when the code changes. Repeat the workflow:

```bash
mvn clean package
docker build -t institute-resource-planner .
docker stop institute-container
docker rm institute-container
docker run -d -p 8080:8080 --name institute-container institute-resource-planner
```

---

# 🧰 Useful Extra Commands

| Command | Purpose |
|---|---|
| `docker exec -it institute-container sh` | Opens a shell inside a running container |
| `docker inspect institute-container` | Shows detailed container configuration and state |
| `docker stats` | Shows live CPU and memory usage |
| `docker restart institute-container` | Restarts a container |
| `docker system df` | Shows Docker disk usage |
| `docker system prune` | Removes unused Docker resources |

---

# 📌 Docker Commands – Quick Revision

| Command | Purpose |
|---|---|
| `docker build` | Builds a Docker image |
| `docker images` | Lists Docker images |
| `docker run` | Creates and starts a container |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker logs` | Displays container logs |
| `docker login` | Logs into Docker Hub |
| `docker tag` | Tags a Docker image |
| `docker push` | Uploads an image |
| `docker pull` | Downloads an image |
| `docker stop` | Stops a container |
| `docker start` | Starts a stopped container |
| `docker rm` | Removes a container |
| `docker rmi` | Removes an image |
| `docker exec` | Runs a command inside a running container |

---

# 🔄 Complete Docker Workflow

```text
Spring Boot Application
          |
          v
    Generate JAR
  (mvn clean package)
          |
          v
      Dockerfile
          |
          v
    Build Docker Image
          |
          v
    Run Container
    (test locally)
          |
          v
     Docker Login
          |
          v
      Tag Image
          |
          v
      Push Image
          |
          v
       Docker Hub
          |
          v
      Pull Image
          |
          v
   Run Container on
    Another Machine
```

# 🎯 Important Interview Questions

**Q1. What is a Dockerfile?**

A Dockerfile is a text file containing instructions to build a Docker image.

**Q2. What is a Docker image?**

A Docker image is a read-only template containing the application, dependencies and runtime required to create a container.

**Q3. What is a Docker container?**

A Docker container is a running or stopped instance of a Docker image.

**Q4. What is Docker Hub?**

Docker Hub is a cloud-based container registry used to store, share and distribute Docker images.

**Q5. What is the difference between Docker push and Docker pull?**

- `docker push` uploads an image to a registry.
- `docker pull` downloads an image from a registry.

**Q6. What is the difference between Docker build and Docker run?**

- `docker build` creates a Docker image.
- `docker run` creates and starts a container from an image.

**Q7. Why do we use Docker tag?**

Docker tag assigns a repository name and version to an image so it can be pushed to a registry.

**Q8. What is the difference between `docker stop` and `docker rm`?**

- `docker stop` stops a running container, but the container still exists and can be started again.
- `docker rm` deletes a stopped container permanently.

**Q9. Why should we avoid using only the `latest` tag?**

`latest` is just a tag name and does not guarantee the newest or a stable version. It makes deployments unpredictable and rollbacks hard. Using version tags such as `1.0.0` gives reproducible deployments.

**Q10. How do you make the Docker image smaller for Spring Boot?**

Use a JRE-based or slim base image, use a multi-stage build, and add a `.dockerignore` file.

**Q11. How do you deploy a new version of the application?**

Rebuild the JAR, build a new image (ideally with a new version tag), push it to Docker Hub, then pull it on the target machine and recreate the container.

---

**Note:** Replace `YOUR_USERNAME` with your actual Docker Hub username. Ensure your Spring Boot application listens on port `8080` and your JAR is generated successfully before building the image.

**Practice Project:** Institute Resource Planner – Spring Boot + Java 21 + Docker