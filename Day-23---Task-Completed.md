# Day 23 Task: Jenkins Freestyle Project for DevOps Engineers.

What is CI/CD?
CI or Continuous Integration is the practice of automating the integration of code changes from multiple developers into a single codebase. It is a software development practice where the developers commit their work frequently into the central code repository (Github or Stash). Then there are automated tools that build the newly committed code and do a code review, etc as required upon integration. The key goals of Continuous Integration are to find and address bugs quicker, make the process of integrating code across a team of developers easier, improve software quality and reduce the time it takes to release new feature updates.

CD or Continuous Delivery is carried out after Continuous Integration to make sure that we can release new changes to our customers quickly in an error-free way. This includes running integration and regression tests in the staging area (similar to the production environment) so that the final release is not broken in production. It ensures to automate the release process so that we have a release-ready product at all times and we can deploy our application at any point in time.

What Is a Build Job?
A Jenkins build job contains the configuration for automating a specific task or step in the application building process. These tasks include gathering dependencies, compiling, archiving, or transforming code, and testing and deploying code in different environments.
![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/6a022625-d62d-4bfd-bb7c-d008e1fe08b5)
![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/3849a998-118f-4cf7-a67b-cdce53880269)

Make Sure adding Jenkins user as admin otherwise we get permission error.

Also add the Git public key on git and Jenkins integration - [Link](https://medium.com/appgambit/ssh-authentication-between-github-and-jenkins-d873dd138db0#:~:text=Once%20logged%20in%20to%20GitHub,allow%20write%20access'%20as%20well.)


Jenkins supports several types of build jobs, such as freestyle projects, pipelines, multi-configuration projects, folders, multibranch pipelines, and organization folders.

## What is Freestyle Projects ?? 🤔
A freestyle project in Jenkins is a type of project that allows you to build, test, and deploy software using a variety of different options and configurations. Here are a few tasks that you could complete when working with a freestyle project in Jenkins:

## Task-01

create a agent for your app. ( which you deployed from docker in earlier task)
Create a new Jenkins freestyle project for your app.
In the "Build" section of the project, add a build step to run the "docker build" command to build the image for the container.
Add a second step to run the "docker run" command to start a container using the image created in step 3.

## Task-02

Create Jenkins project to run "docker-compose up -d" command to start the multiple containers defined in the compose file (Hint- use day-19 Application & Database docker-compose file)
Set up a cleanup step in the Jenkins project to run "docker-compose down" command to stop and remove the containers defined in the compose file.





![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/5c856ec7-c33a-4387-93e2-07fc9f54befd)


![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/a3dbb702-7531-4148-84ea-ada9060e5c95)

![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/6026bae0-7e20-4563-8ed2-5b5ce65b273e)
![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/08b99077-f9fb-4280-8eb2-fac8657a96a3)

![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/df16084b-4db3-4ced-b1ad-5026327366c8)
![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/a6bfb64f-155f-42d9-8a93-ca62b68851fb)

![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/ae1732eb-d060-4b84-8bce-b4de972d6402)

![image](https://github.com/Soumya2424/90DaysOfDevOps/assets/110786889/8d118c90-a384-47e1-89ed-c6ab82adba27)

Thanks for reading!!
Happy Learning :)