
![Linux-wallpapers-1-610x343](https://user-images.githubusercontent.com/110786889/211168741-aae4fb6a-b6d9-43c0-952b-968657340ade.jpg)


# Day 5 Task: Advanced Linux Shell Scripting for DevOps Engineers with User management

If you noticed that there are total 90 sub directories in the directory '2023' of this repository. What did you think, how did I create 90 directories. Manually one by one or using a script, or a command ?

All 90 directories within seconds using a simple command.

mkdir day{1..90}

## Tasks
You have to do the same using Shell Script i.e using either Loops or command with start day and end day variables using arguments -
So Write a bash script createDirectories.sh that when the script is executed with three given arguments (one is directory name and second is start number of directories and third is the end number of directories ) it creates specified number of directories with a dynamic directory name.

Example 1: When the script is executed as

./createDirectories.sh day 1 90

then it creates 90 directories as day1 day2 day3 .... day90

Example 2: When the script is executed as

./createDirectories.sh Movie 20 50 then it creates 50 directories as Movie20 Movie21 Movie23 ...Movie50

Notes: You may need to use loops or commands (or both), based on your preference . [Check out this reference: https://www.geeksforgeeks.org/bash-scripting-for-loop/](https://www.geeksforgeeks.org/bash-scripting-for-loop/)

### * Solution -

![image](https://user-images.githubusercontent.com/110786889/211167770-f59d571f-6145-41d4-8dee-9256b4cdfec2.png)

## * Create a Script to backup all your work done till now.
Backups are an important part of DevOps Engineers day to Day activities The video in References will help you to understand How a DevOps Engineer takes backups (it can feel a bit difficult but keep trying, Nothing is impossible.) Watch [this video](https://youtu.be/aolKiws4Joc)

![image](https://user-images.githubusercontent.com/110786889/211208282-b28fc850-2879-4931-a407-d71a479d82ef.png)
![image](https://user-images.githubusercontent.com/110786889/211208364-4249498a-78bd-40d0-832c-d4cfe6ab2dd4.png)

to view the backup which we just took -


![image](https://user-images.githubusercontent.com/110786889/211208681-cd4588a0-455a-4e97-acfd-9af488053c34.png)

tar in itself just bundles files together (the result is called a tarball), while zip applies compression as well.
Usually you use gzip along with tar to compress the resulting tarball, thus achieving similar results as with zip.
For reasonably large archives there are important differences though.
I have updated the script a little this time with gzip and folder name with date

![image](https://user-images.githubusercontent.com/110786889/211215166-4bd79afc-4fee-4fdf-86a6-a06d29738ef9.png)
 
execute

![image](https://user-images.githubusercontent.com/110786889/211215200-0ce7b1f6-9d4d-48c1-a185-a5a38353b2b7.png)

output 

![image](https://user-images.githubusercontent.com/110786889/211215245-5a5e9041-9370-4602-a85e-e4cb428635ac.png)


## * Read About Cron and Crontab, to automate the backup Script
Cron is the system's main scheduler for running jobs or tasks unattended. A command called crontab allows the user to submit, edit or delete entries to cron. A crontab file is a user file that holds the scheduling information.

Watch This video as a Reference to Task 2 and 3 https://youtu.be/aolKiws4Joc

To configure the jobs in linux we use utility called crontab
to execute the job we need to start a service named crond -

here is the link for reference to understand and setup a cron job - [Link](https://www.cherryservers.com/blog/how-to-use-cron-to-automate-linux-jobs-on-ubuntu-20-04#:~:text=Cron%20is%20a%20Linux%20job,on%20a%20pre%2Dset%20schedule.)

I will be creating a cronjob to run above script automatically on first date of every month at 1 am, so that backup can be taken every month.
 
![image](https://user-images.githubusercontent.com/110786889/211215457-642f3c90-eefc-4acb-879d-07a5f4a0d667.png)

![image](https://user-images.githubusercontent.com/110786889/211215482-f2f5fd12-c0ad-42f1-9102-e2c260bab7ac.png)




