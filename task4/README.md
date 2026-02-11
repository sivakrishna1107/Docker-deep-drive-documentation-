Docker Deep Dive – Task 4


Table of Contents
Introduction

Problem Docker Solves

Virtual Machines vs Docker

Docker Architecture – Installed Components

Dockerfile Deep Dive

Key Docker Commands

Docker Networking

Volumes and Persistence

Docker Compose

Docker Swarm and Container Orchestration

Conclusion

1. Introduction
Docker has become a core technology in modern DevOps workflows, enabling teams to build, ship, and run applications in a portable and reproducible way. It uses containerization to isolate applications from underlying infrastructure and simplifies deployment pipelines across environments.

2. Problem Docker Solves
Applications often behave differently across environments due to variations in operating systems, libraries, configurations, and dependencies. This leads to frequent deployment issues commonly summarized as “it works on my machine.” Docker solves this by packaging an application with all its dependencies into a standard unit called a container image, which runs consistently on any host with Docker Engine installed. Containers are lightweight, fast to start, and easy to reproduce, which improves reliability in development, testing, and production environments.

3. Virtual Machines vs Docker
Virtual Machines (VMs) and Docker containers both provide isolation, but they operate at different layers and with different performance characteristics.

Aspect	Virtual Machines	Docker Containers
Isolation Level	Hardware / hypervisor level	OS kernel (process level) 
​
OS per Unit	Each VM runs a full guest OS	All containers share the host kernel 
​
Typical Size	Gigabytes (full OS + app)	Megabytes (app plus userland) 
​
Startup Time	Seconds to minutes	Milliseconds to seconds 
Density	Fewer VMs per host	Many containers per host
Typical Use Cases	Strong isolation, legacy OS, monoliths	Microservices, CI/CD, stateless apps 
​
VMs are preferable when different kernels or operating systems are required, such as mixing Windows and Linux workloads. Docker is more suitable when you need fast, repeatable deployments on a common Linux kernel with high resource efficiency.

4. Docker Architecture – Installed Components
Docker follows a client–server architecture consisting of the Docker daemon, a REST API, and the Docker CLI.

When Docker Engine is installed on Linux, the following major components become available:

Docker Daemon (dockerd)
The daemon runs in the background, listens for Docker API requests, and manages objects such as images, containers, networks, and volumes. It coordinates lower-level runtimes to create and manage containers.

Docker CLI (docker)
The command-line client allows users to run commands like docker run and docker build, which are translated into API calls sent to the Docker daemon via a Unix socket or TCP.

Internal Runtimes (containerd, runc)

containerd is responsible for the lifecycle of containers, image pulls, and snapshotting.
​

runc is the low-level OCI runtime that sets up Linux namespaces, cgroups, mounts, and then starts the container process.

Storage and Network Drivers
Docker uses storage drivers (such as overlay2) to implement image layers and container filesystems, and network drivers (bridge, host, overlay, none) to provide flexible networking options.

On Ubuntu, installing Docker Engine via the official repository installs these components and systemd units to start and manage the Docker service.

5. Dockerfile Deep Dive
A Dockerfile is a declarative build script that defines how to construct a container image. Each Dockerfile instruction typically creates a new layer in the resulting image.

Example Dockerfile:

text
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
ENV APP_ENV=production
CMD ["python", "app.py"]
Explanation of key instructions:

FROM
FROM python:3.11-slim sets the base image from which the new image will be built. Every Dockerfile must start with a FROM instruction, except in some multi-stage builds. The base image already includes Python 3.11 and minimal userland.
​

WORKDIR
WORKDIR /app defines the working directory for subsequent instructions such as RUN, COPY, and CMD. If the directory does not exist, it is created.

COPY
COPY requirements.txt . copies files from the build context on the host into the image. In this case, it places requirements.txt into /app inside the image.
​

RUN
RUN pip install --no-cache-dir -r requirements.txt executes a build-time command in a new image layer. The results, such as installed dependencies, are stored in that layer and cached for later builds.

COPY (second usage)
COPY . . copies the remainder of the application source code into /app. Placing this after dependency installation helps maximize layer caching during rebuilds.
​

EXPOSE
EXPOSE 8000 documents that the containerized application listens on port 8000. It does not publish the port by itself; publishing still requires a -p or --publish option at runtime.

ENV
ENV APP_ENV=production sets an environment variable that will be present inside the running container.
​

CMD
CMD ["python", "app.py"] provides the default command executed when the container starts. Only the last CMD instruction in a Dockerfile takes effect, and it can be overridden at runtime.
​

6. Key Docker Commands
Docker provides a rich CLI for managing images, containers, volumes, and networks.

Image-related commands

docker build -t myapp:1.0 . – Build an image from a Dockerfile in the current directory and tag it.

docker images – List local images.

docker rmi <image> – Remove an image from the local cache.

Container-related commands

docker run -d -p 8000:8000 --name myapp myapp:1.0 – Run a container in detached mode, publishing port 8000.

docker ps / docker ps -a – List running or all containers.

docker stop <container> and docker rm <container> – Stop and remove containers.

Debugging and inspection

docker logs -f <container> – Follow container logs.

docker exec -it <container> /bin/bash – Open an interactive shell inside a running container.

docker inspect <container-or-image> – Display low-level JSON metadata, including configuration, mounts, and networking.

These commands interact with the Docker daemon via the Docker API, which coordinates state changes for containers and other objects.

7. Docker Networking
Docker networking allows containers to communicate with each other, with the host, and with external networks using different drivers.

7.1 Bridge Network
The bridge driver is the default networking mode for standalone containers. Docker creates a virtual bridge interface on the host (commonly docker0) and connects containers to it using virtual Ethernet devices. Containers on the same bridge network can communicate using IP addresses or container names, and incoming traffic is typically mapped from host to container with port publishing.
​

7.2 Host Network
The host driver places the container directly into the host’s network namespace. The container does not receive its own IP address; instead, it shares the host’s IP and ports. This mode can provide performance benefits for network-intensive workloads but reduces isolation and eliminates NAT-based port mapping.
​

7.3 Overlay Network
The overlay driver is used for multi-host networking in Docker Swarm and similar environments. It creates a virtual network that spans multiple Docker daemons, allowing containers running on different physical or virtual machines to communicate as if they were on the same subnet. Overlay networks support encryption and are essential for distributed microservice architectures.

7.4 None Network
The none driver disables networking for a container, leaving only the loopback interface. This is useful for highly isolated workloads or for scenarios where custom networking is provided manually.
​

8. Volumes and Persistence
Containers are ephemeral by design, and any data written to the container filesystem is lost when the container is removed. Docker provides volumes, bind mounts, and tmpfs mounts to persist and share data.

8.1 Docker Volumes
Volumes are managed by Docker and stored under Docker’s data directory (usually /var/lib/docker/volumes/). They are created and managed through Docker commands, and they are decoupled from the lifecycle of individual containers.
​

Example:

bash
docker volume create appdata
docker run -d -v appdata:/var/lib/myapp myapp:1.0
Volumes are recommended for production data, such as databases and application state, and for sharing data across multiple containers.
​

8.2 Bind Mounts
Bind mounts map an arbitrary directory or file from the host filesystem into a container. The exact host path is specified by the user, such as /home/user/project:/app, and changes are immediately visible in both directions.
​

Example:

bash
docker run -d -v /home/user/code:/app -p 8000:8000 myapp:dev
Bind mounts are especially useful for development workflows, configuration injection, and log viewing, but they are tightly coupled to host directory structure and permissions.
​

8.3 Volumes vs Bind Mounts
Aspect	Docker Volumes	Bind Mounts
Location	Managed under Docker’s data directory 
​	Arbitrary host path 
​
Management	Via Docker CLI (docker volume)	Via host OS tools
Portability	Portable across hosts (with volume drivers)	Tied to host directory layout
Typical Use Cases	Databases, shared app data in production	Local development, configuration, logs
9. Docker Compose
Docker Compose is a tool for defining and running multi-container Docker applications using a YAML configuration file. It allows you to describe services, networks, and volumes and then bring the entire application up or down with a single command.

A typical docker-compose.yml file defines multiple services (such as web and database), their images or build contexts, environment variables, ports, and dependent relationships. When you run docker compose up, Compose creates the necessary networks and volumes, then starts the services in the correct order.
​

Example:

text
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - dbdata:/var/lib/postgresql/data

  web:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db

volumes:
  dbdata:
This simple configuration starts a PostgreSQL database and a web service, connects them via an internal network, and persists database data in a named volume.

10. Docker Swarm and Container Orchestration
Docker Swarm is Docker’s native clustering and orchestration solution. It transforms a group of Docker nodes into a single, logical cluster that you can manage as one.

Key concepts:

Nodes
Nodes are Docker hosts participating in the Swarm. Manager nodes handle cluster state, scheduling, and orchestration, while worker nodes run containers.
​

Services and Tasks
A service defines how to run containers, specifying image, replicas, ports, and configuration. Swarm schedules tasks, which are the actual container instances, across available nodes.
​

Desired State and Reconciliation
Operators declare a desired state, such as “5 replicas of the web service.” Swarm continually monitors the cluster and automatically reschedules tasks when containers or nodes fail, ensuring the desired state is maintained.

Load Balancing and Networking
Swarm includes built-in load balancing, using a routing mesh to expose services on published ports across nodes. Overlay networks enable secure communication between service tasks even when they run on different hosts.

Swarm therefore provides essential orchestration features such as scaling, rolling updates, self-healing, and multi-host networking for containerized applications.

11. Conclusion
Docker provides a comprehensive platform for containerizing applications, simplifying deployment pipelines, and improving consistency across environments. By understanding the problems Docker solves, its architecture, Dockerfile construction, key commands, networking modes, persistent storage options, and orchestration mechanisms such as Docker Swarm, engineers can design and operate robust container-based systems that support modern DevOps practices and microservice architectures.
