
***
Welcome to the Learn-Docker wiki!

# What is Docker
Docker is a containerization platform that allows developers to package applications and their dependencies into lightweight, portable containers, enabling consistent deployment and scaling across various environments.

Overall Status: <b><font color = amber> Differnces between Docker and VMs</b>

| Aspect               | Docker Containers      | Virtual Machines (VMs) |
|--|--|--|
| Technology           | Containerization       | Virtualization |
| Overhead             | Low                    | High |
| Resource Usage       | Lightweight            | Resource-intensive |
| Isolation            | Process-level isolation | Full operating system isolation |
| Startup Time         | Seconds                | Minutes |
| Operating System     | Shares host OS kernel  | Each VM has its own OS kernel |
| Dependency Size      | Small (shared kernel)  | Large (includes full OS) |
| Performance          | Near-native            | Slightly degraded due to virtualization |
| Deployment Flexibility | Can run multiple containers on one host | Each VM requires its own host |
| Scaling              | Horizontal scaling with containers | Vertical scaling with larger VM instances |


![Alt text](https://github.com/BhupeshTongaria/Learn-Docker/blob/94789b9ec745f7611b60236278c3a9a245056404/Docke-vs-VM.png)



-----------------------------------------------------------------------------------------------------------

### 1. **Dockerfile**  
- **What it is**: A text file with instructions to build a Docker image.
- **Purpose**: Defines the environment and steps needed to create a Docker image (e.g., which base image to use, what software to install).
- **Usage**: Used to automate image creation.

### 2. **Docker Image**  
- **What it is**: A read-only template containing the application and its dependencies.
- **Purpose**: Serves as the blueprint for running containers.
- **Usage**: Built from a Dockerfile and stored in a registry (e.g., Docker Hub).

### 3. **Docker Container**  
- **What it is**: A running instance of a Docker image.
- **Purpose**: Provides a lightweight, isolated environment for executing an application.
- **Usage**: Containers are created from images and run the application in isolation.

---

In short:
- **Dockerfile** = Instructions to build an image.
- **Docker Image** = A snapshot of the environment and app.
- **Docker Container** = A running instance of an image.

