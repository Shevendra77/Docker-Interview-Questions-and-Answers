# 🐳 Docker Basic Interview Questions and Answers

## Q1. What is Docker?

**Answer:**

Docker is an open-source containerization platform that allows developers to package applications along with their dependencies into lightweight, portable units called containers.

These containers provide a consistent environment to run applications across different systems, such as development, testing, and production.

---

## Q2. Why do we need Docker?

**Answer:**

Docker is used to containerize applications along with their dependencies, libraries, and configurations so that they can run consistently across different environments.

We need Docker because it solves the common problem of *"It works on my machine, but not on another machine."*

**Example:**

Suppose I develop a Spring Boot application using Java 21 and MySQL 8.0. It works perfectly on my laptop, but when I deploy it to another server, it may fail because of differences in Java versions, configurations, or dependencies.

Docker solves this problem by packaging the application and its required environment into a container.

---

## Q3. Is Docker a Virtual Machine?

**Answer:**

No, Docker is not a virtual machine. Docker primarily uses operating-system-level virtualization to run applications inside containers.

A virtual machine runs its own guest operating system on virtualized hardware, whereas containers share the host operating system kernel.

Therefore, containers are generally more lightweight and start faster than virtual machines.

---

## Q4. What are the main advantages of Docker?

**Answer:**

The main advantages of Docker are:

1. **Environment Consistency:** Runs applications consistently across development, testing, and production.
2. **Portability:** Containers can run on different machines and operating systems with Docker support.
3. **Isolation:** Each container runs independently with its own application dependencies and configuration.
4. **Lightweight:** Containers share the host OS kernel, making them lighter than traditional virtual machines.
5. **Scalability:** Makes it easier to create and run multiple application instances.
6. **Faster Deployment:** Simplifies application deployment and environment setup.

---

## Q5. What is containerization?

**Answer:**

Containerization is a technology that allows applications and their dependencies to run inside isolated environments called containers.

Containers share the host operating system kernel but maintain isolated processes, file systems, and other resources.

It makes applications lightweight, portable, and easier to deploy.

---

## Q6. What is a Docker Container?

**Answer:**

A Docker container is a lightweight, isolated environment created from a Docker image. It provides everything required to run an application, including its dependencies and configuration.

Containers help applications run consistently across different environments.

**Follow-up Questions:**

1. How is a container created?
2. Can multiple containers run from the same image?

---

## Q7. What is a Docker Image?

**Answer:**

A Docker image is a read-only template used to create Docker containers.

It contains application code, libraries, dependencies, and configuration required to run an application.

**Example:**

A Java 21 Docker image provides the Java runtime environment needed to run a Java application.

**Follow-up Questions:**

1. Can we create multiple containers from one image?
2. Is a Docker image editable?

---

## Q8. What is the difference between Docker Image and Container?

**Answer:**

A Docker image is a read-only template, whereas a container is a runnable instance created from that image.

**Example:**

Think of a Docker image as a class in Java and a container as an object created from that class.

| Docker Image | Docker Container |
|---|---|
| Read-only template | Runnable instance |
| Used to create containers | Created from images |
| Immutable by design | Has a writable layer |
| Does not execute applications by itself | Executes applications |

---

## Q9. What is the difference between Docker and Virtual Machines?

**Answer:**

Docker containers share the host operating system kernel, whereas virtual machines run separate guest operating systems on virtualized hardware.

As a result, containers generally require fewer resources and start faster than virtual machines.

| Docker Container | Virtual Machine |
|---|---|
| Shares host OS kernel | Runs a guest OS |
| Lightweight | Generally heavier |
| Starts faster | Generally starts slower |
| Uses a container runtime | Uses a hypervisor |

---

## Q10. What is Container Orchestration?

**Answer:**

Container orchestration is the process of automatically managing multiple containers, including their deployment, scaling, networking, and availability.

Tools such as Kubernetes help manage containerized applications across multiple machines.

**Follow-up Questions:**

1. What is Kubernetes?
2. Why do we need container orchestration?