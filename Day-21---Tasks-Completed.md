# Day 21 Task: Docker Important interview Questions

![image](https://user-images.githubusercontent.com/110786889/221362279-3c246565-2d01-490e-afb3-b45054b959d1.png)

## Questions

### 1. What is the Difference between an Image, Container and Engine?
Image:
An image is a lightweight, standalone, and executable package that includes everything needed to run an application, including code, runtime, libraries, and system tools. In other words, an image is a snapshot of an application's environment at a particular point in time. Docker and other containerization technologies use images as the building blocks for containers.

Container:
A container is a runtime instance of an image. It is an isolated environment that runs the application and its dependencies. Containers provide a lightweight and efficient way to package and deploy applications, as they are isolated from the host system and other containers. Each container has its own file system, networking, and process space, which allows multiple containers to run on the same host without interfering with each other.

Engine:
The container engine is the software that manages the creation, deployment, and orchestration of containers. The most widely used container engine is Docker, which provides a command-line interface and API for managing images and containers. The container engine interacts with the host operating system and hardware to create and manage the containerized environment. It is responsible for tasks such as image management, container lifecycle management, networking, and security.

In summary, an image is a static snapshot of an application's environment, a container is a runtime instance of an image, and the engine is the software that manages the creation and management of containers.

----------------------------------------------------------------------------------------------------------------------------------------------------
### 2. What is the Difference between the Docker command COPY vs ADD?
Both the COPY and ADD commands in Docker are used to copy files and directories from the host system into the Docker image. However, there are a few differences between the two:

Syntax:
The COPY command has a simpler syntax than ADD. The basic syntax for COPY is:

COPY <src> <dest>

where <src> is the file or directory to copy from the host system, and <dest> is the destination path inside the Docker image.

The syntax for ADD is more flexible and allows additional features such as remote URL support, TAR extraction, and automatic compression. The basic syntax for ADD is:

ADD <src> <dest>

where <src> and <dest> have the same meaning as in the COPY command.

File extraction:
The ADD command can automatically extract files from TAR archives and URLs, while COPY cannot. This means that if you need to copy a compressed file or a file from a remote URL, you should use ADD.

Caching:
The COPY command has better caching performance than ADD. When you use COPY, Docker only rebuilds the image if the source file has changed. With ADD, Docker checks the entire context directory (including files that are not being copied) for changes, which can slow down the build process.

Security:
The ADD command can pose a security risk if you use it to copy files from untrusted sources. For example, if you use ADD to download and extract a compressed file from a remote URL, the file could contain malicious code that could compromise the security of the Docker image. Therefore, it's recommended to use COPY instead of ADD whenever possible.

In summary, both the COPY and ADD commands can be used to copy files and directories into a Docker image, but COPY has a simpler syntax and better caching performance, while ADD has additional features such as TAR extraction and remote URL support. However, ADD can pose a security risk if used improperly.

-------------------------------------------------------------------------------------------------------------------------------------------------

### 3. What is the Difference between the Docker command CMD vs RUN?
RUN:
The RUN command is used to execute commands and run scripts during the build process of a Docker image. The commands specified in the RUN instruction are executed in a new layer on top of the current image, and the results of those commands are committed as a new layer on top of the previous one. This allows you to install packages, update the system, and configure the image during the build process. The RUN command is typically used to set up the environment inside the Docker image, such as installing dependencies or setting up configuration files.

CMD:
The CMD command is used to specify the default command to be executed when a container is launched from the Docker image. The CMD instruction can be overridden by providing an alternative command when launching the container. The CMD instruction is typically used to specify the main application or service that should be run when the container starts. If the Dockerfile contains multiple CMD instructions, only the last one will be used.

In summary, the RUN command is used to execute commands during the build process to configure the image, while the CMD command is used to specify the default command to run when the container starts. The RUN command is executed during the build process and its results are committed to the Docker image, while the CMD command is executed when the container is started.

----------------------------------------------------------------------------------------------------------------------------------------------

### 4. How Will you reduce the size of the Docker image?

There are several ways to reduce the size of a Docker image:

Use a smaller base image:
The size of the base image has a significant impact on the overall size of the Docker image. Choosing a smaller base image, such as Alpine Linux, can significantly reduce the size of the final image.

Minimize the number of layers:
Each instruction in a Dockerfile creates a new layer in the final image, so minimizing the number of layers can help reduce the size of the image. Combining multiple instructions into a single instruction using the && operator can help reduce the number of layers.

Remove unnecessary files and directories:
Removing unnecessary files and directories from the Docker image can help reduce its size. For example, removing temporary files and caches generated during the build process can significantly reduce the size of the image.

Use multi-stage builds:
Multi-stage builds allow you to use multiple base images and copy only the necessary files and libraries from each base image into the final image. This can help reduce the size of the final image.

Use .dockerignore:
The .dockerignore file allows you to exclude files and directories from the build context, which can significantly reduce the size of the Docker image. This is especially useful when building images from a directory with many files or large files that are not necessary for the image.

Compress and optimize the Docker image:
After the Docker image has been built, you can use compression tools such as gzip or bzip2 to further reduce its size. Additionally, optimizing the image using tools such as docker-slim can remove unnecessary files and reduce the size of the image.

By using these techniques, you can significantly reduce the size of a Docker image, making it easier to distribute and deploy.

---------------------------------------------------------------------------------------------------------------------------------------------
### 5. Why and when to use Docker?

Docker is a popular containerization technology that allows you to create lightweight, portable, and self-contained environments that can run on any platform. Here are some reasons why and when to use Docker:

Consistency:
Docker ensures consistency between development, testing, and production environments, which makes it easier to develop, test, and deploy applications.

Portability:
Docker containers are portable, which means they can run on any platform that supports Docker, including local machines, cloud providers, and servers. This makes it easier to move applications between different environments and to scale applications up or down as needed.

Isolation:
Docker provides a high degree of isolation between containers, which means that applications running in one container are isolated from applications running in other containers. This makes it easier to manage dependencies and reduces the risk of conflicts between applications.

----------------------------------------------------------------------------------------------------------------------------------------------

### 6. Explain the Docker components and how they interact with each other.
Docker consists of several components that work together to provide a complete containerization solution. Here are the main Docker components and how they interact with each other:

Docker Engine:
Docker Engine is the core component of Docker. It is responsible for managing containers, images, networks, and volumes. Docker Engine runs on the host system and provides a REST API that can be used to interact with it.

Docker Hub:
Docker Hub is a cloud-based registry service that allows you to store and share Docker images. It provides a central location for sharing and discovering Docker images, and it can be used to host both public and private repositories.

Docker Compose:
Docker Compose is a tool that allows you to define and run multi-container Docker applications. It uses a YAML file to define the containers, networks, and volumes that make up the application, and it can be used to start, stop, and manage the application.

Docker Swarm:
Docker Swarm is a native clustering and orchestration solution for Docker. It allows you to create and manage a cluster of Docker nodes, and it provides features such as load balancing, service discovery, and rolling updates.

Docker CLI:
Docker CLI is the command-line interface for Docker. It provides a set of commands that can be used to interact with Docker Engine, Docker Hub, Docker Compose, and Docker Swarm.

Docker Registry:
Docker Registry is a storage system for Docker images. It can be used to store and distribute Docker images, and it can be deployed either locally or in a cloud environment.

These components interact with each other in the following ways:

Docker Engine interacts with Docker Hub and Docker Registry to download and upload Docker images.

Docker Compose uses Docker Engine to create and manage containers, networks, and volumes.

Docker Swarm uses Docker Engine to manage a cluster of Docker nodes and provides features such as load balancing, service discovery, and rolling updates.

Docker CLI provides a command-line interface for interacting with Docker Engine, Docker Hub, Docker Compose, and Docker Swarm.

In summary, Docker consists of several components that work together to provide a complete containerization solution. Docker Engine is the core component that manages containers, images, networks, and volumes. Docker Hub and Docker Registry provide a central location for storing and sharing Docker images. Docker Compose and Docker Swarm provide tools for defining and running multi-container Docker applications and managing a cluster of Docker nodes, respectively. Docker CLI provides a command-line interface for interacting with all the other components.

-----------------------------------------------------------------------------------------------------------------------------------------------

### 7. Explain the terminology: Docker Compose, Docker File, Docker Image, Docker Container?

Here are explanations of the four main terms in Docker:

Docker Compose:
Docker Compose is a tool that allows you to define and run multi-container Docker applications. It uses a YAML file to define the containers, networks, and volumes that make up the application, and it can be used to start, stop, and manage the application.

Docker File:
A Dockerfile is a script that contains a set of instructions that are used to build a Docker image. The instructions in the Dockerfile specify the base image to use, the dependencies to install, the files to copy, and the commands to run.

Docker Image:
A Docker image is a lightweight, standalone, and executable package that contains everything needed to run an application. It includes the application code, the dependencies, the runtime, and the system libraries. Docker images are created from Dockerfiles using the docker build command, and they can be stored and shared using Docker Hub or other container registries.

Docker Container:
A Docker container is a lightweight, standalone, and executable instance of a Docker image. It is created from an image using the docker run command and can be started, stopped, and managed using Docker commands. A container includes the application code, the dependencies, and the runtime environment, but it is isolated from the host system and from other containers.

In summary, Docker Compose is a tool for defining and running multi-container Docker applications, Dockerfile is a script used to build a Docker image, Docker image is a lightweight and portable package that contains everything needed to run an application, and Docker container is a lightweight and isolated instance of a Docker image that can be started, stopped, and managed using Docker commands.

------------------------------------------------------------------------------------------------------------------------------------------------

### 8. In what real scenarios have you used Docker?

If there is a code that developer has tested and in his local computer and now this needs to be deployed on other environment, In this scenario all the dependencies of that project needs to be present on that environment with the same version otherwise the code will not work as expected or wont work at all. In this case Docker is the savior, containers can be created with all the dependencies without disturbing the new environment and that code canbe run here without any issues. As per the requirement volume, network ports can be defined on the Dockerfile.

-------------------------------------------------------------------------------------------------------------------------------------------------    
### 9. Docker vs Hypervisor?
Docker and hypervisors are both technologies used for virtualization, but they operate at different levels and have different use cases.

A hypervisor is a software layer that enables virtualization at the hardware level, allowing multiple operating systems to run on a single physical machine. Each operating system runs in its own isolated virtual machine, with its own dedicated resources such as CPU, memory, and storage. Hypervisors provide strong isolation between the virtual machines, which makes them suitable for running multiple different operating systems and applications on the same physical hardware.

On the other hand, Docker uses containerization to virtualize applications at the operating system level. Docker containers share the same host operating system kernel and use a layered file system to package the application and its dependencies into a single container image. Docker containers are more lightweight than virtual machines, and they can be started and stopped quickly with low overhead. They are also highly portable and can be easily moved between different hosts and environments.

In summary, hypervisors are used for virtualizing entire operating systems and their associated resources, while Docker is used for containerizing applications and their dependencies. Hypervisors provide strong isolation between virtual machines, while Docker containers are more lightweight and portable. Both technologies have their own strengths and use cases, and the choice between them depends on the specific requirements of the application and the environment.

-----------------------------------------------------------------------------------------------------------------------------------------------------

### 10. What are the advantages and disadvantages of using docker?

Advantages of using Docker:

Portability: Docker allows applications to be packaged into portable and self-contained containers that can run on any machine with Docker installed, regardless of the underlying operating system or hardware.

Consistency: Docker provides a consistent and reproducible environment for application development, testing, and deployment. This ensures that applications run the same way in development, testing, and production environments.

Efficiency: Docker containers are lightweight and share the same host operating system kernel, which means they use fewer resources than virtual machines. This makes Docker more efficient than traditional virtualization technologies.

Scalability: Docker can be used to scale applications quickly and easily by spinning up new containers as needed. Container orchestration platforms like Docker Swarm and Kubernetes can be used to manage and scale containerized applications.

Flexibility: Docker can be used with a wide range of programming languages, frameworks, and tools. It also supports a wide range of deployment options, including on-premises, cloud, and hybrid cloud environments.

Disadvantages of using Docker:

Complexity: Docker can be complex to set up and manage, especially for organizations that are new to containerization. It also requires a good understanding of networking and security concepts.

Security: Docker containers can be vulnerable to security threats if they are not configured properly. For example, if a container is running as the root user, it can potentially access the host operating system and other containers on the same host.

Overhead: Docker containers can have a higher overhead compared to running applications directly on the host operating system, especially if multiple containers are running on the same host.

Compatibility issues: Docker containers may have compatibility issues with some older applications or libraries that are not designed to run in a containerized environment. This can require additional effort to modify or update the application to work with Docker.

Learning curve: Docker requires developers and operations teams to learn new tools and concepts, which can be a challenge for some organizations.

Overall, Docker provides many benefits for application development, testing, and deployment, but it also requires careful planning, management, and security considerations to ensure that it is used effectively and efficiently.

----------------------------------------------------------------------------------------------------------------------------------------------------

### 11. What is a Docker namespace?

A Docker namespace is a mechanism used by Docker to provide a layer of isolation and separation between different processes and resources. Docker uses namespaces to create a virtualized environment for each container, so that it can run multiple containers on the same host without conflicts.

There are several types of namespaces used by Docker, including:

PID namespace: This namespace provides process isolation, so that each container has its own set of process IDs (PIDs).

Network namespace: This namespace provides network isolation, so that each container has its own network stack and network interfaces.

Mount namespace: This namespace provides file system isolation, so that each container has its own view of the file system.

IPC namespace: This namespace provides inter-process communication (IPC) isolation, so that each container has its own shared memory segments, semaphores, and message queues.

UTS namespace: This namespace provides hostname and domain name isolation, so that each container has its own hostname and domain name.

Each namespace creates a virtualized environment for a specific resource, which means that each container has its own isolated environment for each resource. This provides strong isolation between containers, which helps to improve security and prevent conflicts between different applications running on the same host.

-----------------------------------------------------------------------------------------------------------------------------------------------

### 12. What is a Docker registry?

A Docker registry is a storage and distribution system for Docker images. Docker images are stored as layers, which are used to build and run Docker containers. A Docker registry is used to store, manage, and distribute Docker images, which can be used by developers to build and deploy containerized applications.

There are several types of Docker registries, including:

Public registry: Docker Hub is the most popular public registry, which allows anyone to store and distribute Docker images publicly. This registry is free to use and provides access to a large number of images.

Private registry: Organizations can set up their own private registry to store and distribute Docker images privately within their own network. This provides greater control over the images and reduces the risk of data leakage.

Third-party registry: There are also several third-party Docker registries available, such as Google Container Registry and Amazon Elastic Container Registry, which can be used to store and distribute Docker images.

Docker registries use a RESTful API to manage images, which allows users to push and pull images to and from the registry. Docker images can be tagged and versioned, which allows users to manage different versions of the same image.

In summary, Docker registries are used to store, manage, and distribute Docker images, which are used to build and run Docker containers. Public, private, and third-party registries are available, which provide different levels of access and control over the images.

-----------------------------------------------------------------------------------------------------------------------------------------------

### 13. What is an entry point?

In Docker, an entry point is the command or script that is executed when a container is started from an image. The entry point specifies the default command to be executed when a container is run, and it can be overridden at runtime by passing additional commands to the docker run command.

The entry point is specified in the Dockerfile using the ENTRYPOINT instruction. This instruction takes the form of a command or a script that is executed when the container starts up. For example, the following Dockerfile sets the entry point to the python command:


__**FROM python:3.8**__

__**COPY . /app**__

__**WORKDIR /app**__

__**ENTRYPOINT ["python", "app.py"]**__


In this example, the python command is the entry point, and it executes the app.py script when the container starts up. If the user runs the container without any additional commands, the app.py script will be executed by default.

The entry point is useful for defining a default behavior for a container, but it can also be overridden by passing additional commands to the docker run command. For example, the following command overrides the entry point and executes a different command in the container:


_**docker run my-image /bin/bash**_

In this case, the entry point specified in the Dockerfile is ignored, and the container runs the /bin/bash command instead.

In summary, the entry point is the default command or script that is executed when a container starts up from an image. It is specified in the Dockerfile using the ENTRYPOINT instruction, and it can be overridden at runtime by passing additional commands to the docker run command.

--------------------------------------------------------------------------------------------------------------------------------------------------

### 14. How to implement CI/CD in Docker?

Implementing continuous integration and continuous delivery/deployment (CI/CD) in Docker involves automating the build, test, and deployment process for Docker containers. Here are the general steps to implement CI/CD in Docker:

Version control: Use a version control system (VCS) like Git to manage the source code for your application.

Build automation: Use a build automation tool like Jenkins or CircleCI to automatically build the Docker images whenever there is a change in the source code. The build process can be defined using a script in the CI tool, which can be triggered on each commit to the VCS.

Testing: Run automated tests on the Docker images to ensure that they meet the required quality standards. This can include unit tests, integration tests, and performance tests.

Deployment automation: Use a deployment automation tool like Kubernetes or Docker Swarm to automate the deployment of Docker images to production. This involves defining the deployment configuration and managing the deployment process using a script or configuration file.

Monitoring: Monitor the running containers and the underlying infrastructure to ensure that the application is running smoothly. Use tools like Prometheus, Grafana, and ELK stack to monitor the container metrics, logs, and performance.

Continuous improvement: Continuously improve the CI/CD process by gathering feedback, analyzing metrics, and identifying areas for improvement. This can involve optimizing the build process, improving the testing strategy, or fine-tuning the deployment configuration.

Overall, implementing CI/CD in Docker involves automating the build, test, and deployment process for Docker containers. This helps to ensure that the application is delivered quickly, reliably, and with high quality.

-----------------------------------------------------------------------------------------------------------------------------------------------------

### 15. Will data on the container be lost when the docker container exits?

The data on the container will not be lost when the Docker container exits if you have stored the data in a Docker volume or a bind mount. However, if the data is stored within the container's filesystem, it will be lost when the container is stopped or deleted.

Docker volumes and bind mounts allow you to store data outside of the container's filesystem, which makes the data persistent even if the container is deleted or recreated. Docker volumes are managed by Docker and are typically preferred for persistent storage. Bind mounts, on the other hand, are stored on the host system and are mapped to a path within the container.

To use a Docker volume, you can create a new volume using the docker volume create command, or you can use an existing volume by specifying the volume name in the docker run command. For example, the following command creates a new volume and mounts it to the /data directory within the container:


_**docker run -v myvolume:/data myimage**_

To use a bind mount, you can specify the host directory and the container directory in the docker run command. For example, the following command mounts the /mydata directory on the host system to the /data directory within the container:


_**docker run -v /mydata:/data myimage**_

In summary, data on a Docker container will not be lost if it is stored in a Docker volume or a bind mount. If the data is stored within the container's filesystem, it will be lost when the container is stopped or deleted. Therefore, it is recommended to use Docker volumes or bind mounts for persistent storage.

--------------------------------------------------------------------------------------------------------------------------------------------------

### 16. What is a Docker swarm?

Docker swarm is a native clustering and orchestration solution for Docker containers. It allows you to create and manage a swarm of Docker nodes, which can be used to run and manage containerized applications across a cluster of hosts.

A Docker swarm consists of a group of Docker nodes that are connected together to form a swarm. The swarm has a leader node, which is responsible for managing the cluster and delegating tasks to worker nodes. The worker nodes are responsible for running containerized applications.

With Docker swarm, you can easily scale containerized applications up or down by adding or removing nodes from the swarm. You can also distribute containerized applications across the cluster to achieve high availability and fault tolerance. Docker swarm provides a built-in load balancing and service discovery mechanism that allows you to expose containerized applications to the outside world.

Docker swarm supports a declarative approach to deployment, which means you can define your desired state of the system and Docker swarm will automatically manage the deployment and scaling of the services to meet that state. You can use Docker Compose or Docker Stacks to define the services and their dependencies, and then deploy them to the swarm using the Docker CLI.

Overall, Docker swarm provides a powerful and flexible platform for managing containerized applications at scale. It simplifies the management and deployment of containerized applications across a cluster of hosts, and provides built-in support for load balancing, service discovery, and high availability.

--------------------------------------------------------------------------------------------------------------------------------------------------
### 17. What are the docker commands for the following

* View running containers:

docker ps

* Command to run the container under a specific name:

_docker run --name <container-name> <image-name>_

* Command to export a Docker container:

_docker export <container-name> > <path-to-save-file>.tar_

* Command to import an already existing Docker image:

_docker import <path-to-docker-image> <image-name>_

* Commands to delete a container:

_docker stop <container-name>_

_docker rm <container-name>_

* Command to remove all stopped containers, unused networks, build caches, and dangling images:

_docker system prune_

Please note that the docker system prune command will delete all stopped containers, unused networks, build caches, and dangling images. Therefore, use 
this command with caution and only if you are sure you want to delete all of these resources.

-------------------------------------------------------------------------------------------------------------------------------------------------------

Thanks for reading!
