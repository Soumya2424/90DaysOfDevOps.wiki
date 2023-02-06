# Day 18 Task: Docker for DevOps Engineers

![image](https://user-images.githubusercontent.com/110786889/215833969-ced4cc45-09cc-450b-926f-8b31b1b1317e.png)

## Docker Compose
Docker Compose is a tool that was developed to help define and share multi-container applications.
With Compose, we can create a YAML file to define the services and with a single command, can spin everything up or tear it all down.
Learn more about docker-compose [visit here](https://tecadmin.net/tutorial/docker/docker-compose/)
## What is YAML?
YAML is a data serialization language that is often used for writing configuration files. Depending on whom you ask, YAML stands for yet another markup language or YAML ain’t markup language (a recursive acronym), which emphasizes that YAML is for data, not documents.
YAML is a popular programming language because it is human-readable and easy to understand.
YAML files use a .yml or .yaml extension.
Read more about it [here](https://www.redhat.com/en/topics/automation/what-is-yaml)
## Task-1
Learn how to use the docker-compose.yml file, to set up the environment, configure the services and links between different containers, and also to use environment variables in the docker-compose.yml file.
![image](https://user-images.githubusercontent.com/110786889/217067381-ab287850-ede4-4f9a-ae85-c32ad943a253.png)
![image](https://user-images.githubusercontent.com/110786889/217067616-0aea3815-dc57-4d61-96db-0cfdac956b3b.png)
![image](https://user-images.githubusercontent.com/110786889/217067722-c3221f48-20ec-4112-851f-1611176c9620.png)
![image](https://user-images.githubusercontent.com/110786889/217067892-52b39d93-643e-42b8-92ce-0df780f2fd32.png)

here is the repository of above project - https://github.com/Soumya2424/Test-and-Learn/tree/master/docker_compose_project1

reference blog - [Link](https://docs.docker.com/compose/gettingstarted/)

[Sample docker-compose.yaml file](https://github.com/LondheShubham153/90DaysOfDevOps/blob/master/2023/day18/docker-compose.yaml)

## Task-2
* Pull a pre-existing Docker image from a public repository (e.g. Docker Hub) and run it on your local machine.
![image](https://user-images.githubusercontent.com/110786889/217057387-417460e4-9b6d-4140-acfa-ac776e6d72e7.png)
![image](https://user-images.githubusercontent.com/110786889/217057501-47bd8692-6f68-477c-942c-8b10669035a8.png)
![image](https://user-images.githubusercontent.com/110786889/217057618-4629cf76-cc73-4b90-8c7a-f138788853b7.png)

* Run the container as a non-root user (Hint- Use usermod  command to give user permission to docker). Make sure you reboot instance after giving permission to user.
![image](https://user-images.githubusercontent.com/110786889/217057980-2503e04c-ead5-4f31-a780-ec078ed793d3.png)

* Inspect the container's running processes and exposed ports using the docker inspect command.

* Use the docker logs command to view the container's log output.
![image](https://user-images.githubusercontent.com/110786889/217062436-33c1fce4-7bb7-42eb-a718-c3b30d86331d.png)



* Use the docker stop and docker start commands to stop and start the container.
![image](https://user-images.githubusercontent.com/110786889/217062049-67607007-4d47-4ce2-97e3-dba6ac2b8501.png)


* Use the docker rm command to remove the container when you're done.
![image](https://user-images.githubusercontent.com/110786889/217058562-b8e5e676-59d9-4c79-bde3-41453f06e218.png)

Thanks for reading!