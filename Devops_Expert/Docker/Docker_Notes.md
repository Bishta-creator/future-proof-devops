################################################################################################################################################
################################################################################################################################################
----Topic 1 :- Basic, VM vs Container, Architecture, Namespace, Cgroup, Container Lifecycle ----
================================================================================================================================================
Docker Founder :- Solomon Hykes
1.1. What is Docker?
Docker is a platform to build, ship and run applications in containers. A container packages the application with its libraries, dependencies and configuration. This helps it run the same way on a developer's laptop, a test server and the cloud, so it solves the 'it works on my machine' problem.

=>For example, I used Docker to run a Python app without installing Python on my machine.

------------------------------------------------------------------------------------------------------------------------------------------------1.2.What is a container?
A container is an isolated process that has everything the application needs. It shares the host's OS kernel, so it is lightweight. We use it to run applications separately without them disturbing each other.

-------------------------------------------------------------------------------------------------------------------------------------------------
1.3.What is the difference between an image and a container?
An image is a read-only template with the application and its dependencies. A container is an instance created from that image. We can create many containers from one image

-------------------------------------------------------------------------------------------------------------------------------------------------
1.4. Image vs Container
• Image :- A read only template. It contains the OS files, library, and application.
• Container :- A running instance of an image
• One image can xreate many containers
=>Example :- Image is a class, container is an object. Image is a receipe, container is the dish.

Interview Line :- An image is  a read-only template. A container is a running instance of that image.

-------------------------------------------------------------------------------------------------------------------------------------------------
1.5.How is a container different from a virtual machine?
A virtual machine has its own full guest OS, but a container shares the host's OS kernel. So containers are usually smaller, start faster and use fewer resources. VMs give stronger isolation. We choose based on what the application needs.


1.6. When would you use a VM instead of a container?
I would use a VM when I need a different OS kernel or stronger isolation. For example, to run a Windows application on a Linux server.

-----------------------------------------------------------------------------------------------------------------------------------------------
1.7.What is the difference between RUN and CMD?
RUN executes while building the image. CMD sets the default command when the container starts.

------------------------------------------------------------------------------------------------------------------------------------------------1.8. Docker Architecture

• Docker Client (docker): The CLI tool that takes your commands and sends them to the daemon via a REST API.
• Docker Daemon (dockerd): The background service that listens for API requests and manages images, containers, networks, and volumes.
• Registry (e.g., Docker Hub): The storage repository where Docker images are pushed to and pulled from.
• containerd: The high-level container runtime that manages the complete container lifecycle (image transfer, storage, execution).
• runc: The low-level OCI runtime that interfaces with the OS kernel to actually create and run the container.


1.9.Explain Docker’s architecture.
Docker uses a client-server architecture. The client sends commands to the Docker daemon through a REST API. The daemon manages images, containers, networks, and volumes, and interacts with registries like Docker Hub to pull or push images. To run a container, the daemon delegates to containerd, which uses runc to create it.

-------------------------------------------------------------------------------------------------------------------------------------------------
1.10.How a Container Works Inside Linux
A container is a normal Linux process that is isolated from other processes. Linux namespaces give it its own view of processes, network, hostname and filesystem. Cgroups control how much CPU and memory it can use. So namespaces provide isolation, and cgroups provide resource limits.

=>Example of setting limits:- #docker run -d --memory=512m --cpus=1 nginx  (This container can use up to 512 MB of RAM and 1 CPU.)

• Namespace: what the container can see
• Cgroup: how much the container can use

1.11.What happens if a container crosses its memory limit?
If it needs more memory than its limit and the kernel can't free enough, the kernel can kill a process in the container. This is called an OOM (Out Of Memory) kill.

-------------------------------------------------------------------------------------------------------------------------------------------------
1.12.What is a Dockerfile?
A Dockerfile is a text file with instructions to build an image. Docker follows these instructions step by step. This lets us build the image in a repeatable way.

-----------------------------------------------------------------------1.13.What is Docker Hub?
Docker Hub is a registry for Docker images. We can push our images to it and pull images from it. This makes sharing applications easy.

-------------------------------------------------------------------------------------------------------------------------------------------------
1.13.Install Docker on RHEL
#sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
#sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
#sudo systemctl enable --now docker
#docker --version
#docker info

• systemctl enable means Docker starts automatically after reboot.
• docker info shows total containers, images, storage driver, and plugins.

** To run Docker without sudo: #sudo usermod -aG docker username **

1.14 Why do we need sudo for Docker by default?
The Docker client talks to the Docker daemon through a Unix socket (/var/run/docker.sock). The daemon runs as root, and by default only root and the docker group can use this socket.

-------------------------------------------------------------------------------------------------------------------------------------------------1.15 Image Commands
#docker pull nginx:alpine -> Downloads the image from Docker Hub (the default registry)
#docker images -> Lists images on your machine
#docker rmi nginx:alpine -> Removes the image
#docker image prune -> Removes dangling images (no tag, and not used)
#docker history nginx:alpine -> Shows the layers and how they were built
#docker inspect nginx:alpine -> Shows full details in JSON (ports, environment variables, etc.)

-- Missing points
• In nginx:alpine, nginx is the image name and alpine is the tag. This variant is based on Alpine Linux, so it is small.
• If you give no tag, Docker uses latest. This does not always mean the newest version.
• docker rmi normally fails if a container uses the image, even a stopped one. Remove the container first.
• docker image prune -a removes all images not used by any container, so be careful.

Q1. What is a dangling image?
An image with no tag that no other image depends on. It often appears when you rebuild an image with the same name and tag.

Q2. What is the difference between docker history and docker inspect?
history shows how the image was built, layer by layer. inspect shows its configuration and metadata.

----------------------------------------------------------------------------------------------------------------------------------------------
1.16 Run a Container
#docker run hello-world -> Tests that Docker is working. Prints a message and exits
#docker run -d --name web -p 8080:80 nginx:alpine -> Runs nginx in the background. Open http://localhost:8080
#docker run -it --name os1 ubuntu:22.04 bash -> Opens a bash shell inside an Ubuntu container
#docker run --rm ubuntu:22.04 date -> Prints the date, then removes the container

--Flags to remember
• -d : Detached mode. Run in background.
• -i : Interactive. Keep input open.
• -t : Give a terminal.
• -it : Together, used to enter a container shell.
• --name : Give your own name. Otherwise Docker gives a random name.
• -p 8080:80 : Port mapping. Host port 8080 goes to container port 80.
• -e : Environment variable. Example -e NAME=jibran
• -v : Volume or mount.
• --rm : Delete the container automatically after it stops.
• --restart unless-stopped : Restart automatically after crash or reboot.
• --network : Connect to a network.
• --cpus=1 and --memory=512m : CPU and RAM limit. This is cgroup in action.

** Rule: Whatever you write after the image name becomes a command inside the container. **
#docker run ubuntu:22.04 date
#docker run ubuntu:22.04 sleep 30

First runs date and stops. Second runs for 30 seconds and stops. A container lives only as long as its main process lives. This is the most important line of this set.

-------------------------------------------------------------------------------------------------------------------------------------------------1.17 Container Lifecycle Commands
#docker ps -> Lists running containers
#docker ps -a -> Lists all containers, including stopped ones
#docker stop web -> Stops the container gracefully
#docker start web -> Starts a stopped container
#docker restart web -> Stops it, then starts it again
#docker kill web -> 	Stops it immediately
#docker rm web -> Removes a stopped container
#docker rm -f web -> Force removes, even if it is running
#docker container prune -> Removes all stopped containers

Missing points
• stop sends SIGTERM, waits (10 seconds by default on Linux), then sends SIGKILL.
• kill sends SIGKILL directly, so the app gets no time to clean up.
• ps shows running containers. ps -a shows all, including stopped.
• stop sends a polite signal and waits 10 seconds. kill stops immediately.
• rm deletes a stopped container. rm -f force deletes a running container.
• Delete all containers :-  docker rm -f $(docker ps -aq)
• docker ps -q gives only container IDs. This is used inside other commands.

Interview questions

Q1. What is the difference between docker stop and docker kill?
stop gives the app time to shut down properly. kill ends it at once.

Q2. What is the difference between docker exec and docker run?
exec runs a command inside an existing running container. run creates a new container.

-------------------------------------------------------------------------------------------------------------------------------------------------1.18 Work Inside a Running Container
#docker exec web hostname ->	Shows the container's hostname (by default, its short ID)
#docker exec web cat /etc/os-release ->	Shows the Linux distro inside the container
#docker logs web ->	Shows the logs
#docker logs -f web	-> Follows new logs live (Ctrl+C to exit)
#docker logs --tail 50 web -> Shows the last 50 lines
#docker inspect web ->	Shows full details in JSON
#docker stats ->	Shows live CPU, memory and network usage
#docker top web ->	Shows processes running in the container
#docker cp file.txt web:/tmp/ ->	Copies from host to container
#docker cp web:/etc/hosts ./hosts ->	Copies from container to host

• exec runs a new command inside a running container.
• Type exit to come out. The container keeps running.
• logs shows STDOUT and STDERR of the container.
• inspect gives full JSON details: IP, mounts, network, environment.
• Get only the IP: #docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
• stats shows live CPU and memory usage.
• cp copies files between host and container.

** Warning: Do not use docker attach in daily work. Pressing Ctrl+C there can stop the container. Use exec. **

-------------------------------------------------------------------------------------------------------------------------------------------------1.19  Exit Codes
• Exit code 0 means success.
• Exit code 137 means the container was killed, mostly due to low memory. This is called OOM Killed.
• Exit code 1 means the application failed.
Check with docker ps -a. You will see Exited (0) or Exited (137).

*** Practice for Set 1:- ***
#docker --version
#docker info | head -20
#docker pull nginx:alpine
#docker images
#docker run -d --name web -p 8080:80 nginx:alpine
#docker ps
#curl http://localhost:8080
#docker logs web
#docker exec -it web sh
#hostname
#cat /etc/os-release
#exit
#docker stats --no-stream
#docker stop web
#docker ps -a
#docker start web
#docker rm -f web
#docker run --rm ubuntu:22.04 date
#docker run -it --name os1 ubuntu:22.04 bash

==================================================================================================================================================================================================================================================================================================

