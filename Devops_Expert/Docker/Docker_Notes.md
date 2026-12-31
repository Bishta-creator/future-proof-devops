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

