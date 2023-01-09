# Day 6 Task: File Permissions and Access Control Lists

![setfacl](https://user-images.githubusercontent.com/110786889/211351268-1e3cd9dc-7fca-4099-931b-ccbca6c56f74.png)

Today is more on Reading, Learning and Implementing File permissions
The concept of Linux File permission and ownership is important in Linux. Here, we will be working on Linux permissions and ownership and will do tasks on both of them. Let us start with the Permissions.

Please read this article for detailed understanding of permissions in Linux - [Linux File Permissions](https://linuxcommand.org/lc3_lts0090.php)

## Tasks - 
### Create a simple file and do ls -ltr to see the details of the files.


![image](https://user-images.githubusercontent.com/110786889/211356085-9c65f265-ac22-4d0b-9832-0d0f99d699dc.png)


![image](https://user-images.githubusercontent.com/110786889/211357834-22532319-1526-4ad5-86fd-681b25208d81.png)


* here the owner and group of this directory is user sumi and permission for this directory is a s follows -
1. owner - read + write + execute
2. group - read + write + execute
3. others - read + execute

Now I have modified the permissions of this directory.
![image](https://user-images.githubusercontent.com/110786889/211360318-0b23a9c1-e3d2-4696-9d69-498d3b9fea1f.png)

![image](https://user-images.githubusercontent.com/110786889/211360195-40512218-e4d2-4c7f-992b-03bc5d43d69f.png)

## Write an article about File Permissions based on your understanding.

File permissions in Linux are based off of the user and group that owns the file. Each file or directory has three associated types of permissions: read, write, and execute. The read permission allows users to view the contents of a file or directory, while the write permission allows users to make changes to the file or directory. The execute permission allows users to run programs or scripts stored in a directory.

In addition to the three basic file permissions, Linux systems also allow users to set special permissions on files and directories. These special permissions include setuid, setgid, and sticky bits. Setuid and setgid allow users to run programs as if they were the owner of the file, while the sticky bit ensures that the files in a directory can only be deleted by the owner.

referring this link for special permissions -[Special Permission](https://www.geeksforgeeks.org/setuid-setgid-and-sticky-bits-in-linux-file-permissions/)

### Read about ACL and try out the commands getfacl and setfacl
referring this link for ACL(Access Control List) [ACL](https://www.geeksforgeeks.org/access-control-listsacl-linux/)

![image](https://user-images.githubusercontent.com/110786889/211374258-7530d2fc-1d0b-41ad-aae3-0dbb037f1ca8.png)
