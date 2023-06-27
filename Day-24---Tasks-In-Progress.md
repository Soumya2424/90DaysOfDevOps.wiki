# Day 24 Task: Complete Jenkins CI/CD Project

Let's make a beautiful CI/CD Pipeline for your Node JS Application 😍

Did you finish Day 23?
Day 23 was all about Jenkins CI/CD, make sure you have done it and understood the concepts. As today You will be doing one Project End to End and adding it to your resume :)

As you have worked with Docker and Docker compose, it will be good to use it in a live project.

## Task-01
Fork [this](https://github.com/LondheShubham153/node-todo-cicd.git) repository:
Create a connection to your Jenkins job and your GitHub Repository via GitHub Integration.
Read About [GitHub WebHooks](https://betterprogramming.pub/how-too-add-github-webhook-to-a-jenkins-pipeline-62b0be84e006) and make sure you have CICD setup
Refer [this](https://youtu.be/nplH3BzKHPk) video for the entire project


### To add a GitHub webhook to Jenkins, follow these steps:

* Install the GitHub plugin in Jenkins:

* Go to Jenkins dashboard and click on "Manage Jenkins" on the left-hand side.
* Select "Manage Plugins."
* In the "Available" tab, search for "GitHub Integration Plugin."
* Check the box next to the plugin and click on "Install without restart" button.
* Generate an access token in GitHub:

* Go to your GitHub account settings.
* Click on "Developer settings" in the left sidebar.
* Select "Personal access tokens."
* Click on "Generate new token."
* Give it a meaningful name and select the required scopes or permissions.
* Click on "Generate token" and make note of the generated token. You will need it later.
* Configure GitHub Webhook in your GitHub repository:

* Go to your GitHub repository.
* Click on "Settings" tab.
* Select "Webhooks" in the left sidebar.
* Click on "Add webhook."
* In the "Payload URL" field, enter the URL of your Jenkins server, followed by /github-webhook/ (e.g., https://your-jenkins-server/github-webhook/).
* Select the content type as "application/json."
* In the "Secret" field, you can optionally enter a shared secret to secure the communication between GitHub and Jenkins (not mandatory).
* Choose the events that should trigger the webhook. Typically, you would select "Just the push event" or other events as per your requirements.
* Click on "Add webhook" to save the configuration.
* Configure Jenkins to receive the webhook:

* Go to your Jenkins dashboard.
* Click on "Manage Jenkins" on the left-hand side.
* Select "Configure System."
* Scroll down to the "GitHub" section.
* Click on the "Advanced" button.
* In the "GitHub Servers" section, click on "Add."
* Enter a name for the server, e.g., "GitHub."
* In the "API endpoint" field, enter https://api.github.com.
* In the "Credentials" field, click on "Add" to add your GitHub access token.
* Enter your GitHub username and paste the access token you generated earlier.
* Click on "Test Connection" to verify the connection with GitHub.
* Once the connection is successful, click on "Save" to save the configuration.
* Configure a Jenkins job to build on webhook trigger:

* Open the Jenkins job you want to trigger on webhook.
* Click on "Configure" to edit the job.
* Scroll down to the "Build Triggers" section.
* Check the box next to "GitHub hook trigger for GITScm polling."
* Save the job configuration.
* Now, whenever a push event or the selected events occur in your GitHub repository, Jenkins will receive the webhook and trigger the corresponding job based on the configuration.




## Task-02
In the Execute shell run the application using Docker compose
You will have to make a Docker Compose file for this Project (Can be a good open source contribution)
Run the project and give yourself a treat:)
For Reference and entire hands-on Project visit [here](https://youtu.be/nplH3BzKHPk)

