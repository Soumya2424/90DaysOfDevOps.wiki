# Docker Cheat Sheet

![image](https://user-images.githubusercontent.com/110786889/221044443-4f66728b-4f92-4872-8a6b-1a5f047e5d65.png)


## Basic Commands:
### Image Commands:

* docker images: Shows a list of all the Docker images that are currently stored locally.
* docker pull <image-name>: Downloads a Docker image from a Docker registry.
* docker rmi <image-id>: Deletes a Docker image from the local Docker registry.
* Container Commands:
* docker run <image-name>: Creates a new container from the specified Docker image and runs it.
* docker ps: Shows a list of all the currently running Docker containers.
* docker stop <container-id>: Stops a running Docker container.
* docker rm <container-id>: Deletes a Docker container.

## Intermediate Commands:
### Image Commands:
* docker build: Builds a Docker image from a Dockerfile.
* docker tag: Tags a Docker image with a specified name and/or version.
* docker push: Pushes a Docker image to a Docker registry.

## Container Commands:
* docker start: Starts a stopped container.
* docker restart: Restarts a running container.
* docker pause: Pauses a running container.
* docker unpause: Unpauses a paused container.
* docker logs: Shows the logs of a container.

## Dockerfile Commands:
* FROM: Sets the base image for the Dockerfile.
* RUN: Executes a command in the Docker image.
* COPY: Copies files from the host machine to the Docker image.
* ADD: Copies files from the host machine to the Docker image, and also supports URLs and unpacking archives.
* WORKDIR: Sets the working directory for the Docker image.
* CMD: Specifies the default command to run when the container starts.
* EXPOSE: Exposes a port for the container.

## Advanced Commands:
### Image Commands:
* docker history: Shows the history of a Docker image.
* docker inspect: Shows detailed information about a Docker image.
* docker diff: Shows the difference between a Docker image and the container created from it.

## Container Commands:
* docker exec: Executes a command in a running container.
* docker attach: Attaches to a running container and allows you to interact with it.
* docker top: Shows the running processes in a container.
* docker stats: Shows resource usage statistics for a container.

## Networking Commands:
* docker network create: Creates a new Docker network.
* docker network ls: Shows a list of all Docker networks.
* docker network inspect: Shows detailed information about a Docker network.
* docker network connect: Connects a container to a Docker network.
* docker network disconnect: Disconnects a container from a Docker network.

## Volume Commands:
* docker volume create: Creates a new Docker volume.
* docker volume ls: Shows a list of all Docker volumes.
* docker volume inspect: Shows detailed information about a Docker volume.
* docker volume rm: Deletes a Docker volume.

Thanks for reading!