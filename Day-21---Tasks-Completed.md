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



