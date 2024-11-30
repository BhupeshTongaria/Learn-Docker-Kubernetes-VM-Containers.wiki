### Common Commands:  
- **`run`**: Create and run a new container from an image  
- **`exec`**: Execute a command in a running container  
- **`ps`**: List containers  
- **`build`**: Build an image from a Dockerfile  
- **`pull`**: Download an image from a registry  
- **`push`**: Upload an image to a registry  
- **`images`**: List images  
- **`login`**: Authenticate to a registry  
- **`logout`**: Log out from a registry  
- **`search`**: Search Docker Hub for images  
- **`version`**: Show the Docker version information  
- **`info`**: Display system-wide information  

---

### Management Commands:  
- **`builder`**: Manage builds  
- **`buildx`***: Docker Buildx  
- **`compose`***: Docker Compose  
- **`container`**: Manage containers  
- **`context`**: Manage contexts  
- **`image`**: Manage images  
- **`manifest`**: Manage Docker image manifests and manifest lists  
- **`network`**: Manage networks  
- **`plugin`**: Manage plugins  
- **`system`**: Manage Docker  
- **`trust`**: Manage trust on Docker images  
- **`volume`**: Manage volumes  

---

### Swarm Commands:  
- **`swarm`**: Manage Swarm  

---

### Additional Commands:  
- **`attach`**: Attach local standard input, output, and error streams to a running container  
- **`commit`**: Create a new image from a container's changes  
- **`cp`**: Copy files/folders between a container and the local filesystem  
- **`create`**: Create a new container  
- **`diff`**: Inspect changes to files or directories on a container's filesystem  
- **`events`**: Get real-time events from the server  
- **`export`**: Export a container's filesystem as a tar archive  
- **`history`**: Show the history of an image  
- **`import`**: Import the contents from a tarball to create a filesystem image  
- **`inspect`**: Return low-level information on Docker objects  
- **`kill`**: Kill one or more running containers  
- **`load`**: Load an image from a tar archive or STDIN  
- **`logs`**: Fetch the logs of a container  
- **`pause`**: Pause all processes within one or more containers  
- **`port`**: List port mappings or a specific mapping for the container  
- **`rename`**: Rename a container  
- **`restart`**: Restart one or more containers  
- **`rm`**: Remove one or more containers  
- **`rmi`**: Remove one or more images  
- **`save`**: Save one or more images to a tar archive (streamed to STDOUT by default)  
- **`start`**: Start one or more stopped containers  
- **`stats`**: Display a live stream of container(s) resource usage statistics  
- **`stop`**: Stop one or more running containers  
- **`tag`**: Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE  
- **`top`**: Display the running processes of a container  
- **`unpause`**: Unpause all processes within one or more containers  
- **`update`**: Update configuration of one or more containers  
- **`wait`**: Block until one or more containers stop, then print their exit codes  

---

### Global Options:  
- `--config string`: Location of client config files (default `~/.docker`)  
- `-c, --context string`: Name of the context to use to connect to the daemon  
- `-D, --debug`: Enable debug mode  
- `-H, --host list`: Daemon socket to connect to  
- `-l, --log-level string`: Set the logging level (`debug`, `info`, `warn`, `error`, `fatal`)  
- `--tls`: Use TLS (implied by `--tlsverify`)  
- `--tlscacert string`: Trust certs signed only by this CA (default `~/.docker/ca.pem`)  
- `--tlscert string`: Path to TLS certificate file (default `~/.docker/cert.pem`)  
- `--tlskey string`: Path to TLS key file (default `~/.docker/key.pem`)  
- `--tlsverify`: Use TLS and verify the remote  
- `-v, --version`: Print version information and quit  

**Run `docker COMMAND --help` for more information on a specific command.**



---

## **Docker Commands used**

### **Information Commands**
- `docker info`: Display system-wide information about Docker.
- `docker version`: Show Docker version information.
- `docker images`: List all images on the system.
- `docker ps`: List all running containers.
- `docker ps -a`: List all containers (including stopped ones).
- `docker history <image>`: Show the history of an image.
- `sudo systemctl status docker`: Use `systemctl status` with root privileges to  check the status of the Docker daemon.
- `cat /etc/os-release`
- `docker run alpine:3.17`
- `docker run alpine:3.17`
- `docker run -it alpine:3.17 /bin/ash`
- `cat /etc/os-release`
- `whoami`
- `docker container rm <CONTAINER_ID>`

docker build -t welcome-to-docker . 
docker run -d -p 8080:3000 --name web-server
$ docker run -it --rm -d -p 8080:80 --name web nginx








### **Container Management Commands**
- `docker stop <container_name>`: Stop a running container.
- `docker run <image>`: Run a container from the specified image (e.g., `docker run hello-world`).
- `docker pull <image>`: Download an image from a registry.
- `docker run ubuntu`: Run a container from the Ubuntu image.
- `docker run nginx`: Run a container from the Nginx image.

### **Miscellaneous Commands**
- `clear`: Clear the terminal screen.

---