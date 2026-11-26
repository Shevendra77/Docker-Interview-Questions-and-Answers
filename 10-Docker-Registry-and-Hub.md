# 🐳 Docker Registry and Docker Hub – Interview Questions and Answers

## 📘 1. Docker Registry Fundamentals

### ❓ Q1. What is a Docker Registry?

A Docker Registry is a storage and distribution system used to store and distribute Docker Images.

### ❓ Q2. What is Docker Hub?

Docker Hub is a cloud-based public Docker Registry where developers can store, share, and download Docker Images.

### ❓ Q3. What is the difference between Docker Registry and Docker Hub?

| Docker Registry | Docker Hub |
|---|---|
| A system for storing and distributing images | A hosted Docker Registry service |
| Can be public or private | Provides public and private repositories |
| Can be self-hosted | Hosted by Docker |

### ❓ Q4. What is a Docker Repository?

A Docker Repository is a collection of related Docker Images, usually identified by different tags.

💡 **Example:**

```text
username/my-app:1.0
username/my-app:2.0
```

Both images belong to the `my-app` repository.

### ❓ Q5. What is the difference between an Image and a Repository?

| Image | Repository |
|---|---|
| A template used to create containers | A collection of related images |
| Identified by image ID and tags | Identified by repository name |
| Contains application files and dependencies | Stores different versions of an image |

---

## 🔧 2. Important Docker Hub Commands

### ❓ Q6. How do you log in to Docker Hub?

```bash
docker login
```

It authenticates your Docker client with Docker Hub.

### ❓ Q7. How do you log out from Docker Hub?

```bash
docker logout
```

It logs out your Docker client from the registry.

### ❓ Q8. How do you download an image from Docker Hub?

```bash
docker pull nginx
```

It downloads the Nginx image from Docker Hub by default.

### ❓ Q9. How do you upload an image to Docker Hub?

First, tag the image with your Docker Hub username:

```bash
docker tag my-app:1.0 username/my-app:1.0
```

Then push it:

```bash
docker push username/my-app:1.0
```

It uploads the image to your Docker Hub repository.

### ❓ Q10. How do you search for Docker Images?

```bash
docker search nginx
```

It searches Docker Hub for images matching the specified term.

---

## 🧩 3. Important Docker Registry Concepts

### ❓ Q11. What is an Image Tag?

An Image Tag is a label used to identify a specific version or variant of a Docker Image.

💡 **Example:**

```bash
nginx:latest
nginx:1.27
```

### ❓ Q12. What is the `latest` tag?

The `latest` tag is a conventional tag often used to identify a default image version.

It does not automatically mean the newest version.

### ❓ Q13. What is a Private Docker Repository?

A Private Repository restricts access to authorized users.

It is useful for storing company and application images securely.

### ❓ Q14. What is a Public Docker Repository?

A Public Repository allows users to access and download images without requiring repository-specific access permission.

### ❓ Q15. What is a Private Docker Registry?

A Private Docker Registry is a registry managed by an organization to store and distribute its Docker Images privately.

---

## 🚀 4. Docker Image Tagging and Versioning

### ❓ Q16. How do you tag a Docker Image?

```bash
docker tag my-app:1.0 username/my-app:1.0
```

It creates another tag for the existing image.

### ❓ Q17. Why do we use Docker Image Versioning?

Image versioning helps identify different application releases.

It provides:

- Better release management.
- Easy rollback.
- Consistent deployments.
- Clear identification of application versions.

### ❓ Q18. What is the difference between `docker pull` and `docker push`?

| `docker pull` | `docker push` |
|---|---|
| Downloads an image from a registry | Uploads an image to a registry |
| Used to retrieve images | Used to share images |

---

## 🧪 5. Scenario-Based Interview Questions

### ❓ Q19. How do you share your application image with another developer?

We can push the image to Docker Hub and share its repository name.

The other developer can download it using:

```bash
docker pull username/my-app:1.0
```

### ❓ Q20. What happens if you push an image without logging in?

Docker Hub may reject the push because authentication is required for uploading to an account's repository.

### ❓ Q21. How do you download a specific version of an image?

```bash
docker pull nginx:1.27
```

It downloads the specified Nginx image tag.

### ❓ Q22. Why should we avoid using the `latest` tag in production?

The `latest` tag may point to a different image version over time.

> [!TIP]
> Using explicit version tags helps make deployments more predictable.

---

## ⚡ Quick Revision

| Command | Purpose |
|---|---|
| `docker login` | Log in to Docker Hub |
| `docker logout` | Log out from Docker Hub |
| `docker search` | Search for images |
| `docker pull` | Download an image |
| `docker push` | Upload an image |
| `docker tag` | Tag an image |
| `docker images` | List local images |

## ⭐ Most Important Interview Questions

1. What is a Docker Registry?
2. What is Docker Hub?
3. What is the difference between Docker Registry and Docker Hub?
4. What is a Docker Repository?
5. What is an Image Tag?
6. What is the purpose of the `latest` tag?
7. How do you push an image to Docker Hub?
8. How do you pull a specific image version?
9. What is a Private Docker Registry?
10. Why should we avoid using the `latest` tag in production?

---

➡️ **Next Topic:** Advanced Docker – Interview Questions and Answers