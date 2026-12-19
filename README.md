<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b31cf384-9828-4c75-af14-c31f1c77f2a7" />









# 🐳 Docker – Complete Documentation

## 1. What is Docker?

Docker is an open-source containerization platform that allows developers to build, package, ship, and run applications inside lightweight, portable, and isolated containers.

**In simple words:** Docker packages an application along with its dependencies so that it can run consistently across different environments.

### Why Docker?
- Solves the "It works on my machine" problem.
- Provides application isolation.
- Makes deployment faster and easier.
- Ensures consistency across environments.
- Supports scalability and portability.
- Uses fewer resources than traditional Virtual Machines.

---

## 2. What is Containerization?

Containerization is a technology that packages an application and its dependencies into a container.

A container runs in an isolated environment while sharing the host operating system's kernel.

### Benefits
- Lightweight
- Portable
- Fast startup
- Resource efficient
- Consistent deployment
- Easy scaling

---

## 3. Docker Architecture

Docker follows a Client-Server architecture.

### Main Components

**1. Docker Client**
- Provides the command-line interface.
- Allows users to interact with Docker.
- Sends commands to the Docker Daemon.

**2. Docker Daemon (dockerd)**
- Runs in the background.
- Manages Docker images, containers, networks, and volumes.
- Receives and processes Docker API requests.

**3. Docker Host**
- The machine where Docker Engine runs.
- Stores and manages containers, images, networks, and volumes.

**4. Docker Registry**
- Stores and distributes Docker images.
- Docker Hub is a popular public registry.
- Private registries can also be used.

**5. Docker Engine**
- The core technology used to build and run containers.
- Includes the Docker Daemon, APIs, and container runtime components.

### Docker Architecture Flow

Docker Client → Docker Daemon → Docker Objects

Docker Objects include:
- Images
- Containers
- Networks
- Volumes

---

## 4. Important Docker Components

### 4.1 Docker Image

A Docker Image is a read-only template used to create Docker containers.

Example:
```bash
docker pull node:18
docker images
```

### 4.2 Docker Container

A Docker Container is a running or stopped instance of a Docker image.

Example:
```bash
docker run -d --name mycontainer node:18
docker ps
```

### 4.3 Dockerfile

A Dockerfile is a text file containing instructions used to build a Docker image.

Example:
```dockerfile
FROM node:18
WORKDIR /app
COPY . .
CMD ["node", "app.js"]
```

### 4.4 Docker Volume

A Docker Volume is used to persist application data even after a container is removed.

Example:
```bash
docker volume create myvolume
docker volume ls
```

### 4.5 Docker Network

Docker Network allows containers to communicate with each other and other network endpoints.

Example:
```bash
docker network create mynetwork
docker network ls
```

### 4.6 Docker Registry

A Docker Registry stores Docker images.

Examples:
- Docker Hub
- Amazon Elastic Container Registry (Amazon ECR)
- GitHub Container Registry

---

## 5. Docker vs Virtual Machine

| Docker Container | Virtual Machine |
|---|---|
| Shares host OS kernel | Runs a guest OS |
| Lightweight | Generally heavier |
| Starts quickly | Generally takes longer to start |
| Uses fewer resources | Uses more resources |
| Application-level isolation | Hardware-level virtualization |

---

## 6. Important Docker Commands

### Check Docker Installation
```bash
docker --version
docker version
docker info
```

### Docker Image Commands
```bash
docker images
docker pull node:18
docker build -t myapp:v1 .
docker rmi myapp:v1
docker image inspect myapp:v1
docker image history myapp:v1
```

### Docker Container Commands
```bash
docker ps
docker ps -a
docker run -d --name mycontainer myapp:v1
docker start mycontainer
docker stop mycontainer
docker restart mycontainer
docker rm mycontainer
docker logs mycontainer
docker inspect mycontainer
docker exec -it mycontainer bash
```

### Docker System Commands
```bash
docker system df
docker system prune
docker system prune -a
```

**Note:** Prune commands can delete unused Docker resources. Review what will be removed before running them.

### Docker Hub Commands
```bash
docker login
docker tag myapp:v1 username/myapp:v1
docker push username/myapp:v1
docker pull username/myapp:v1
docker logout
```

---

## 7. Important Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| FROM | Specifies the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files into the image |
| ADD | Copies files and supports additional features such as archive extraction |
| RUN | Executes commands while building the image |
| CMD | Provides the default command when a container starts |
| ENTRYPOINT | Defines the main executable for a container |
| EXPOSE | Documents the port the application listens on |
| ENV | Sets environment variables |
| ARG | Defines build-time variables |
| USER | Sets the user for subsequent instructions and runtime |
| VOLUME | Declares a mount point for persistent or shared data |
| LABEL | Adds metadata to an image |

### Difference Between CMD and ENTRYPOINT

- CMD provides default commands or arguments that can be overridden.
- ENTRYPOINT defines the main executable that normally remains fixed.

### Difference Between COPY and ADD

- COPY simply copies files and directories.
- ADD also supports archive extraction and remote URL sources, so COPY is preferred for ordinary file copying.

---

## 8. Docker Image Lifecycle

1. Write a Dockerfile.
2. Build a Docker image.
3. Tag the image.
4. Push the image to a registry.
5. Pull the image when required.
6. Create and run a container.
7. Stop or remove the container when no longer needed.

### Image Building
```bash
docker build -t myapp:v1 .
```

### Run Container
```bash
docker run -d -p 3000:3000 --name myapp myapp:v1
```

---

## 9. Docker Port Mapping

Port mapping connects a port on the host machine to a port inside the container.

Syntax:
```bash
docker run -p HOST_PORT:CONTAINER_PORT image_name
```

Example:
```bash
docker run -d -p 3000:3000 myapp:v1
```

Here:
- Host Port: 3000
- Container Port: 3000

---

## 10. Docker Networking

Docker networking enables communication between containers and external systems.

### Types of Docker Networks

**1. Bridge Network**
- Default network for standalone containers.
- Allows containers on the same bridge network to communicate.

**2. Host Network**
- Shares the host network namespace.
- Provides no separate network isolation for the container.

**3. None Network**
- Disables normal external network connectivity for the container.

**4. Overlay Network**
- Enables communication between containers across multiple Docker hosts.
- Commonly used with Docker Swarm.

**5. Macvlan Network**
- Assigns containers their own MAC addresses on a network.

### Network Commands
```bash
docker network ls
docker network create mynetwork
docker network inspect mynetwork
docker network connect mynetwork mycontainer
docker network disconnect mynetwork mycontainer
docker network rm mynetwork
```

---

## 11. Docker Volumes

Volumes provide persistent storage for container data.

### Types of Storage

**1. Volumes**
- Managed by Docker.
- Recommended for persistent application data.

**2. Bind Mounts**
- Connect a host file or directory to a container path.

**3. tmpfs Mounts**
- Store temporary data in host memory.
- Data is not persisted when the container stops or is removed.

### Volume Commands
```bash
docker volume create myvolume
docker volume ls
docker volume inspect myvolume
docker volume rm myvolume
```

Run a container with a volume:
```bash
docker run -d -v myvolume:/app/data myapp:v1
```

---

## 12. Docker Compose

Docker Compose is a tool used to define and manage multi-container applications using a YAML configuration file.

Example: `compose.yaml`

```yaml
services:
  web:
    image: myapp:v1
    ports:
      - "3000:3000"
    restart: unless-stopped
```

### Docker Compose Commands
```bash
docker compose up -d
docker compose down
docker compose ps
docker compose logs
docker compose build
docker compose restart
```

---

## 13. Docker on AWS EC2

AWS EC2 provides virtual servers where Docker can be installed and used to deploy containerized applications.

### Deployment Workflow

1. Launch an EC2 instance.
2. Connect to EC2 using SSH or PuTTY.
3. Install Docker Engine.
4. Start and enable the Docker service.
5. Clone the application repository.
6. Navigate to the project directory.
7. Build the Docker image.
8. Run the Docker container.
9. Verify the running container.
10. Test the application through a browser.

### Important Commands for Amazon Linux 2023

```bash
sudo dnf update -y
sudo dnf install docker git -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```

After adding the user to the Docker group, reconnect to the session.

Verify Docker:
```bash
docker --version
docker ps
```

---

## 14. Docker Troubleshooting

| Problem | Possible Solution |
|---|---|
| Docker command not found | Install Docker and check PATH |
| Permission denied | Check Docker group permissions |
| Image not found | Verify image name and tag |
| Container exits | Check container logs |
| Port already allocated | Use another host port |
| Application not accessible | Check port mapping and security groups |
| Build failed | Verify Dockerfile and build context |
| Container keeps restarting | Inspect logs and startup command |

Useful debugging commands:
```bash
docker logs container_name
docker inspect container_name
docker ps -a
docker events
docker stats
```

---

## 15. Docker Best Practices

- Use trusted and maintained base images.
- Prefer smaller images where practical.
- Use `.dockerignore` to exclude unnecessary files.
- Avoid running containers as root when possible.
- Never store passwords or secret keys inside Dockerfiles.
- Use environment variables or secret-management solutions for configuration.
- Use multi-stage builds when appropriate.
- Keep images updated.
- Use meaningful image tags.
- Monitor container resource usage.
- Avoid exposing unnecessary ports.
- Scan images for vulnerabilities.

---

## 16. Docker vs Docker Compose vs Kubernetes

| Technology | Main Purpose |
|---|---|
| Docker | Builds and runs containers |
| Docker Compose | Manages multi-container applications |
| Kubernetes | Orchestrates containers across a cluster |

---

## 17. My Hands-on Docker Projects

### Project 01 – Node.js Application Deployment

**Technologies:** Node.js, Docker, AWS EC2, Linux, Git & GitHub.

Implemented:
- Created a Node.js HTTP server.
- Wrote a Dockerfile.
- Used Node.js 18 as the base image.
- Configured the working directory.
- Copied application files into the image.
- Configured the container startup command.
- Prepared the application to run on port 3000.

### Project 02 – Personal Cloud Portfolio Using Docker

**Technologies:** Node.js, HTML, CSS, Docker, AWS EC2, Linux, Git & GitHub.

Implemented:
- Created a personal Cloud Engineer portfolio webpage.
- Designed a responsive layout using HTML and CSS.
- Added gradient backgrounds and a glass-style card.
- Created an HTTP server using Node.js.
- Containerized the application using Docker.
- Configured the application to listen on port 3000.

---

## 18. Important Docker Interview Questions

1. What is Docker?
2. What is containerization?
3. What is the difference between Docker and a Virtual Machine?
4. What is Docker Architecture?
5. What is Docker Engine?
6. What is a Docker Image?
7. What is a Docker Container?
8. What is a Dockerfile?
9. What is Docker Hub?
10. What is the difference between CMD and ENTRYPOINT?
11. What is the difference between COPY and ADD?
12. What is Docker Networking?
13. What are Docker Volumes?
14. What is Docker Compose?
15. What is port mapping?
16. What is the difference between EXPOSE and -p?
17. What are Docker image layers?
18. What is a multi-stage Docker build?
19. How do you check container logs?
20. How do you troubleshoot a stopped container?

---

## 19. Conclusion

Docker simplifies application development, packaging, and deployment through containerization.

By combining Docker with AWS EC2, Linux, Git, and GitHub, we can build practical cloud deployment workflows.

**My Learning Philosophy:**

Learn → Practice → Build → Deploy → Improve 🚀

**Building my journey towards becoming a skilled DevOps / AWS Cloud Engineer!**

