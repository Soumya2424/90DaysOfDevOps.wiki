# Day 19 Task: Docker for DevOps Engineers

![image](https://user-images.githubusercontent.com/110786889/221044906-7f087b26-4850-4fce-ab33-e9f8a7428885.png)


## Task-1


hints:




Use the docker-compose down command to stop and remove all containers, networks, and volumes associated with the application

* Create a multi-container docker-compose file which will bring UP and bring DOWN containers in a single shot ( Example - Create application and database container )
* Use the docker-compose up command with the -d flag to start a multi-container application in detached mode.
![image](https://user-images.githubusercontent.com/110786889/220163994-00014575-6447-42e1-9601-94eb4b95192c.png)
![image](https://user-images.githubusercontent.com/110786889/220165213-68a412b4-8fe0-48f9-9067-87a6eeb4ee67.png)

* Use the docker-compose scale command to increase or decrease the number of [replicas](https://stackoverflow.com/questions/63408708/how-to-scale-from-within-docker-compose-file) for a specific service. You can also add replicas in deployment file for auto-scaling.
![image](https://user-images.githubusercontent.com/110786889/220178253-2ff6aa2a-9b16-418d-8acc-ea59a7115140.png)

![image](https://user-images.githubusercontent.com/110786889/220177077-67f8971a-44a4-436b-b5e8-d597d0da97a6.png)

* Use the docker-compose ps command to view the status of all containers, and docker-compose logs to view the logs of a specific service.

![image](https://user-images.githubusercontent.com/110786889/220177193-4d5893f0-efc3-4d98-a303-95ae8d6d7b26.png)

![image](https://user-images.githubusercontent.com/110786889/220177376-f3b10ef9-b261-4c67-be86-3f7bae1f0f3c.png)

* Use the docker-compose down command to stop and remove all containers, networks, and volumes associated with the application
![image](https://user-images.githubusercontent.com/110786889/220178623-82813ea6-4294-4d08-b38e-a85a0d4e920a.png)

Reference blog - [docker_compose](https://www.freecodecamp.org/news/run-multiple-containers-with-docker-compose/)

Here is the repository for this project -[docker compose project](https://github.com/Soumya2424/Test-and-Learn/tree/master/super-app)

# Task-2
Learn how to use Docker Volumes and Named Volumes to share files and directories between multiple containers.
Create two or more containers that read and write data to the same volume using the docker run --mount command.

**Container 1 **

![image](https://user-images.githubusercontent.com/110786889/221036350-5f816381-da8a-4caf-80ba-b66777e87905.png)

![image](https://user-images.githubusercontent.com/110786889/221036239-ab618ffe-82c6-4c42-a7e0-27ba220e4690.png)

![image](https://user-images.githubusercontent.com/110786889/221036754-f310ab04-eace-43d4-83ec-0976e6f237db.png)

**volume creation -**
![image](https://user-images.githubusercontent.com/110786889/221037450-b554398f-cab7-4fe7-b52d-32e49c91be79.png)

![image](https://user-images.githubusercontent.com/110786889/221038339-9567f2cc-30ef-4c86-b268-61812b36348b.png)

**container 2 with mounting above created volume**

![image](https://user-images.githubusercontent.com/110786889/221040084-b1511fdd-ac18-4d1b-9073-fbc7a7055692.png)

![image](https://user-images.githubusercontent.com/110786889/221040619-1499810c-864b-4de2-96b9-f4ebd7a937b8.png)

**stopping container 2 and starting container1 by mounting the same volume to verify that the data is the same in all containers **

![image](https://user-images.githubusercontent.com/110786889/221042049-d5f4cd0d-0e30-4de4-8035-01ab8e282d2d.png)

![image](https://user-images.githubusercontent.com/110786889/221041637-2791aa6e-5a0d-4b59-9fe5-006ce579e1b0.png)

We can see the content in both containers are same.

Thanks for reading!

