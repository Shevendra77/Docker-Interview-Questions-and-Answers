# 🌐 Docker Networking – Interview Questions and Answers

## 📘 1. Docker Networking Fundamentals

### ❓ Q1. What is Docker Networking?
Docker Networking allows containers to communicate with each other, the host machine, and external networks.

Simple Example:

Suppose we have a Spring Boot application and a MySQL database running inside separate Docker containers.
- Spring Boot runs inside the app-container.
- MySQL runs inside the mysql-container.
- Both containers communicate through a Docker network.
Instead of connecting through localhost, the Spring Boot application connects to MySQL using the MySQL container's name.

### ❓ Q2. Why do we use Docker Networking?
We use Docker Networking to:
- Enable communication between containers.
- Connect containers to external networks.
- Isolate application services.
- Allow containers to communicate securely.

### ❓ Q3. What is a Docker Network?
A Docker Network is a virtual network that allows containers to communicate with each other.

### ❓ Q4. What are the different types of Docker Networks?
Docker provides these main network drivers:

| Network Driver | Purpose |
|---|---|
| **Bridge** | Connects containers on the same host |
| **Host** | Shares the host network |
| **None** | Disables container networking |
| **Overlay** | Connects containers across multiple Docker hosts |
| **Macvlan** | Assigns a MAC address to a container |

## 🧩 2. Important Docker Network Types

### ❓ Q5. What is a Bridge Network?
A Bridge Network is the default network driver for standalone containers.  
It allows containers on the same Docker host to communicate with each other.

### ❓ Q6. What is the difference between Default Bridge and User-Defined Bridge?

| Default Bridge | User-Defined Bridge |
|---|---|
| Created automatically by Docker | Created manually by users |
| Containers communicate using IP addresses | Containers can communicate using container names |
| Limited network configuration | Supports better network configuration |
| Uses default bridge network | Uses a custom bridge network |

### ❓ Q7. What is Host Networking?
Host Networking allows a container to share the host machine's network namespace.  
It does not require separate port mapping.

### ❓ Q8. What is None Networking?
None Networking disables external network connectivity for a container.  
The container has only its loopback interface.

### ❓ Q9. What is an Overlay Network?
An Overlay Network allows containers running on different Docker hosts to communicate with each other.  
It is commonly used in Docker Swarm.

### ❓ Q10. What is Macvlan Networking?
Macvlan Networking assigns a MAC address to a container, making it appear as a separate physical device on the network.

## 🔧 3. Important Docker Networking Commands

### ❓ Q11. How do you list Docker Networks?
```bash
docker network ls
```

It displays all available Docker Networks.

### ❓ Q12. How do you create a Docker Network?
```bash
docker network create my-network
```

It creates a new user-defined bridge network by default.

### ❓ Q13. How do you inspect a Docker Network?
```bash
docker network inspect my-network
```

It displays detailed information about the network.

### ❓ Q14. How do you connect a container to a Docker Network?
```bash
docker network connect my-network my-container
```

It connects an existing container to the specified network.

### ❓ Q15. How do you disconnect a container from a Docker Network?
```bash
docker network disconnect my-network my-container
```

It disconnects the container from the specified network.

### ❓ Q16. How do you remove a Docker Network?
```bash
docker network rm my-network
```

It removes the specified network if no containers are connected to it.

### ❓ Q17. How do you remove unused Docker Networks?
```bash
docker network prune
```

It removes unused custom networks.

## 🚀 4. Container Communication and Port Mapping

### ❓ Q18. How do containers communicate with each other?
Containers connected to the same user-defined bridge network can communicate using their container names.

### ❓ Q19. What is Port Mapping in Docker?
Port Mapping connects a port on the host machine to a port inside the container.

💡 **Example:**
```bash
docker run -d -p 8080:80 nginx
```

Here:
- `8080` is the host port.
- `80` is the container port.

### ❓ Q20. What is the difference between `EXPOSE` and `-p`?

| `EXPOSE` | `-p` |
|---|---|
| Documents the container port | Publishes a container port |
| Written in Dockerfile | Used with `docker run` |
| Does not publish the port automatically | Maps host and container ports |

## 🧪 5. Scenario-Based Interview Questions

### ❓ Q21. How do you allow two containers to communicate?
Create a user-defined bridge network and connect both containers to it.

💡 **Example:**
```bash
docker network create app-network

docker run -d --name app1 --network app-network nginx

docker run -d --name app2 --network app-network nginx
```

Now both containers can communicate using their container names.

### ❓ Q22. Can containers communicate without port mapping?
Yes. Containers connected to the same Docker network can communicate using their container ports without publishing those ports to the host.

### ❓ Q23. How do you check which network a container is connected to?
```bash
docker inspect my-container
```

It displays the container's network configuration.

### ❓ Q24. What happens if two containers are on different bridge networks?
By default, containers on different bridge networks cannot directly communicate with each other.  
They need a common network or another configured communication path.

## ⚡ Quick Revision

| Command | Purpose |
|---|---|
| `docker network ls` | List networks |
| `docker network create` | Create a network |
| `docker network inspect` | Inspect a network |
| `docker network connect` | Connect a container |
| `docker network disconnect` | Disconnect a container |
| `docker network rm` | Remove a network |
| `docker network prune` | Remove unused networks |
| `docker run -p` | Publish container ports |

## ⭐ Most Important Interview Questions

- What is Docker Networking?
- Why do we use Docker Networking?
- What are the different types of Docker Networks?
- What is a Bridge Network?
- What is the difference between Default Bridge and User-Defined Bridge?
- What is Host Networking?
- What is an Overlay Network?
- What is Port Mapping?
- How do containers communicate with each other?
- What is the difference between `EXPOSE` and `-p`?

➡️ **Next Topic:** Docker Compose – Interview Questions and Answers