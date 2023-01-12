# Day 7 Task: Understanding package manager and systemctl


![linux-package-management-1](https://user-images.githubusercontent.com/110786889/211890364-49fe0ccc-f0fe-4ad3-a505-8e0dcdadf058.jpg)

## What is a package manager in Linux?
In simpler words, a package manager is a tool that allows users to install, remove, upgrade, configure and manage software packages on an operating system. The package manager can be a graphical application like a software center or a command line tool like apt-get or pacman.


## What is a package?
A package is usually referred to an application but it could be a GUI application, command line tool or a software library (required by other software programs). A package is essentially an archive file containing the binary executable, configuration file and sometimes information about the dependencies.

Different kinds of package managers
Package Managers differ based on packaging system but same packaging system may have more than one package manager.

For example, RPM has Yum and DNF package managers. For DEB, you have apt-get, aptitude command line based package managers.

## Tasks
* You have to install docker and jenkins in your system from your terminal using package managers
I have followed this official document for docker installation on centos -

![image](https://user-images.githubusercontent.com/110786889/212136629-1883b283-f413-4732-8914-583ffd7ffdbb.png)

![image](https://user-images.githubusercontent.com/110786889/212136505-6378f478-2715-4fad-af7e-b36726494ff9.png)

* Write a small blog or article to install these tools using package managers on Ubuntu and CentOS

For an Linux Operating more then one package managers can be present to install the required packages.
For examples below I have mentioned package managers for Ubuntu and Centos. 

Ubuntu:

1. apt (Advanced Package Tool): It is a package manager used to install, upgrade, remove, and configure software packages on Ubuntu systems.

2. dpkg (Debian Package): It is a low-level package manager used to build and install Debian packages.

3. apt-get: It is a command-line tool used to install, upgrade, and remove packages on Ubuntu systems.

4. aptitude: It is a menu-based package manager that provides a more advanced way to manage packages on Ubuntu systems.

CentOS:

1. yum (Yellowdog Updater Modified): It is a command-line package manager used to manage packages on CentOS systems.

2. rpm (Red Hat Package Manager): It is a command-line package manager used to install, upgrade, and remove software packages on CentOS systems.

3. dnf (Dandified Yum): It is a package manager used to manage packages on CentOS systems.



4. yumex (Yum Extender): It is a graphical user interface used to manage packages on CentOS systems.