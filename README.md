# Docker-Knowledge-Hub
A collection of Docker concepts, project, commands, architecture diagram, and practical examples.

# DOCKER
# ------
Docker is a containerization platform that packages an application along with its dependencies into a Docker Image and runs it as a Container consistently across different environments.

# COMPONENTS
# ----------

# Developer
Creates the configuration fo the Application in a code and defines the docker file.

# Dockerfile
It consits of instructions that which file to copy, which dependencies to install, which ports to expose, based on which command to start the application. So based on this file docker will package the application to crate Image.

# Docker Client
the Docker Client receives the command. The Docker Client acts as the interface between the developer and Docker. It does not build images or run containers itself. Instead, it forwards requests to the Docker Daemon.

# Docker Daemon
The Docker Daemon is the main engine of Docker. When it receives a request from the Docker Client, it reads the Dockerfile and starts executing each instruction step by step. It creates image layers, manages images, manages containers,
manages networks, and manages volumes. Almost all Docker operations are actually performed by the Docker Daemon.

# Docker Image
The Docker Daemon is the main engine of Docker. When it receives a request from the Docker Client, it reads the Dockerfile and starts executing each instruction step by step. It creates image layers, manages images, manages containers,
manages networks, and manages volumes. Almost all Docker operations are actually performed by the Docker Daemon.

# Docker Registry (Docker Hub)
Once the image is created, the developer can push it to a registry using: docker push myapp:v1
The Docker Client sends the request to the Docker Daemon, which uploads the image to Docker Hub. The registry stores Docker Images and makes them available for download from other machines or Kubernetes clusters.

Docker Pull: When another machine or Kubernetes needs the image, it performs a pull operation.

# Docker Container
he Docker Client sends the request to the Docker Daemon. The Docker Daemon takes the image, creates a writable layer on top of it, allocates CPU and memory resources, configures networking, and starts the application process.
This running instance is called a Container.

# Docker Volume
Containers are temporary. If a container is deleted, its internal data may be lost. Docker Volumes provide persistent storage. The Docker Daemon manages volumes separately from containers. Even if the container is recreated, 
the data stored in the volume remains available.

# Docker Network

When containers need to communicate with each other, Docker creates networks. The Docker Daemon manages these networks and assigns IP addresses to containers. Through Docker Networks, containers can communicate using container names 
instead of remembering IP addresses.

# FLOW
# ----

Developer
    ↓
Creates Application Code

app.py

    ↓
Creates Dockerfile

Dockerfile

    ↓
Runs Command

docker build -t myapp:v1 .

    ↓
Docker Client
Receives Command

    ↓
Docker Daemon
Reads Dockerfile
Executes Instructions
Creates Image

    ↓
Docker Image Created

Then again Developer needs to run the command to update the above created image in Hub

Developer
    ↓
Runs Command

docker push myapp:v1

    ↓
Docker Client

    ↓
Docker Daemon

    ↓
Docker Hub

# For now docker operations are completed. Now Kubernetes Part (Flow)

Developer creates:

deployment.yaml
service.yaml

Inside deployment.yaml:

image: mydockerhub/myapp:v1

Then:

kubectl apply -f deployment.yaml

kubectl
    ↓
API Server
    ↓
etcd
    ↓
Controller Manager
    ↓
ReplicaSet
    ↓
Scheduler
    ↓
Kubelet
    ↓
Container Runtime

Container Runtime
     ↓
Pull Image
From Docker Hub
     ↓
Create Container
     ↓
Run Application

# Summery 
Developer writes application code and a Dockerfile. Using docker build, Docker Client sends the request to Docker Daemon, which reads the Dockerfile and creates a Docker Image. Using docker push, the image is stored in Docker Hub. 
The developer then creates Kubernetes YAML files referencing that image. When kubectl apply is executed, Kubernetes schedules Pods, and the Container Runtime pulls the image from Docker Hub and starts containers, making the application
available.
