**DOCKER NOTES**





**1. Traditional Application Setup**



Without Docker



Hardware → Host OS → Application





Applications are installed directly on the OS



Dependency conflicts may happen (Java version, libraries, etc.)



Hard to move application to another machine



**2. Virtualization (VM)**



Concept



Virtualization is not actual hardware, but it behaves like real hardware



Implemented using a Hypervisor (VMware, VirtualBox, Hyper-V)



Hardware → Host OS → Hypervisor → VM (Software) → Guest OS → Application





Key Points



Each VM has its own Guest OS



Heavy in size (GBs)



Slow startup



Uses more RAM \& CPU



Good isolation but less efficient



**3. Containerization (Docker)**

Hardware → Host OS → Docker Engine → Containers → Applications





Key Advantages



Lightweight (no guest OS)



Portable (runs same on any machine)



Fast startup



Scalable (multiple containers from same image)



Efficient resource usage



Process-level isolation



Containers share the Host OS kernel, unlike VMs.



**4. What is Docker?**



Docker is a tool to achieve containerization



It helps to:



Build applications



Package dependencies



Run applications consistently across environments



**5. Docker Architecture (Beginner View)**

**Docker Engine consists of:**



Docker Client



CLI (docker run, docker ps)



User interacts with Docker through this



Docker Daemon (dockerd)



Runs in background



Listens to client requests



Responsible for:



Creating containers



Running containers



Managing images



Creating volumes \& networks



Docker Registry



Stores Docker Images



Example: Docker Hub



Docker Client → Docker Daemon → Docker Registry



**6. Docker Image**



Image is a lightweight, read-only template



Contains:



OS libraries



Application



Dependencies



Used to create containers



From one image, we can run multiple containers (scaling)



Example:



One Image → Many Containers



**7. Docker Container**



Container is a running instance of an image



It occupies memory and CPU at runtime



Containers are:



Isolated



Fast



Ephemeral (can be destroyed easily)



**8. Docker Hub**



Cloud-based image repository



Contains official images:



OS (ubuntu, alpine)



Web servers (nginx, apache)



Databases (mysql, postgres)



Docker automatically pulls images if not available locally



**9. Docker Volumes (Storage)**



Used to persist data



Data is not lost even if container stops or is deleted



Solves container ephemeral nature



**10. Docker Networking**



Allows containers to:



Communicate with each other



Communicate with host system



Types:



Bridge (default)



Host



Overlay (used in Swarm)



**11. Docker Compose**



Used to manage multiple containers



Defined using docker-compose.yml



Helpful for:



Microservices



Multi-tier applications (App + DB)



**12. Important Docker Commands**

Version

docker --version



List Containers

docker ps        # running containers

docker ps -a     # all containers



Run Container

docker run <image>





Creates and runs a container



Pulls image automatically if not present



Execute Inside Container

docker exec <container> ls

docker exec <container> ls -a





Used to access container filesystem



**13. Dockerfile**



A text file with instructions to build an image



Automates image creation



Common instructions:



FROM



RUN



COPY



CMD



ENTRYPOINT


**VM = OS virtualization**

**Docker = Application virtualization**



