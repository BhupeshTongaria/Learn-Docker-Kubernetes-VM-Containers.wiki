---
## Before VMs and Containers 
Best video content : [link](https://www.youtube.com/watch?v=eyNBf1sqdBQ)]
- **Application Deployment**: Applications were deployed directly on physical servers.
  - **One application per server** to avoid conflicts, leading to underutilized server capacity.
  
---

## Virtual Machines (VMs)
- **What are VMs?**  
  VMs simulate an entire machine, including its operating system.  
  A **hypervisor** is software that allows multiple VMs to run on a single server.  
  Each VM operates with its **own OS** and is isolated from others.

- **Advantages and Disadvantages**  

| **Advantages**                               | **Disadvantages**                                                                 |
|---------------------------------------------|-----------------------------------------------------------------------------------|
| Full isolation between VMs                  | Consumes significant disk space (separate OS for each VM)                        |
| Can run multiple OS types on the same server| Slow to start (requires booting the OS)                                          |
| Hardware abstraction for each VM            | High RAM and CPU usage                                                           |
| Fault isolation                              | Requires licenses for each OS used                                               |

---

## Containers
- **What are Containers?**  
  Containers simulate a specific application rather than an entire machine.  
  A container packages an application along with all its files, configurations, and dependencies, making it portable across environments.  

- **Advantages and Disadvantages**  

| **Advantages**                      | **Disadvantages**                                                                 |
|-------------------------------------|-----------------------------------------------------------------------------------|
| Smaller in size                     | Requires the same type of OS on both the container image and the host machine     |
| Lightweight and fast to start       | If the host OS fails, all containers running on it go down                        |
| Consumes less RAM and CPU power     |                                                                                   |

---

### **VM vs Container Architecture**
![VM vs Container Architecture](https://github.com/user-attachments/assets/f895ece7-8784-4527-bb2f-ccf4139baa86)

**Summary**:  
- **VMs** are suitable for running diverse applications with different OS requirements.  
- **Containers** are lightweight, faster, and ideal for running multiple instances of similar workloads efficiently.  

---


***

# What is Docker
Docker is a containerization platform that allows developers to package applications and their dependencies into lightweight, portable containers, enabling consistent deployment and scaling across various environments.

Docker file > Docker Image [built by Docker software and stored in Repo/Image galleries/DockerHub] > Docker container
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

### Volume : dedicated folder on the host machine, a container can create files in this Volume, and can be used by future containers and other containers simultaneously

## Docker commands 
```
 - Docker ps 
 - Docker build 
 - Docker Volume create shared-stuff [create a shared Volume on host machine ]
 - Docker init [cerate a docker default configurations]
 - Docker build -t xxx_1.0.7 -f dockerfile .
```