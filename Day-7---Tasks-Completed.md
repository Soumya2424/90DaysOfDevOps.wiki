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
### Docker Installation

I have followed this link for docker installation on centos, its official documentation from docker. [Docker Installation in Centos](https://docs.docker.com/engine/install/centos/)
I have followed this link for docker installation on ubuntu, its official documentation from docker - [Docker Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

here are some screeshots (centos) -
![image](https://user-images.githubusercontent.com/110786889/212135784-e6d54457-54b1-40e3-9db6-544f3616907f.png)
![image](https://user-images.githubusercontent.com/110786889/212140022-f95bc837-e742-464a-92cf-31edd63f64cd.png)
![image](https://user-images.githubusercontent.com/110786889/212140171-3c5a6feb-30b0-4c26-8da1-e09fcec24f65.png)

here are some screeshots (ubuntu) -
![image](https://user-images.githubusercontent.com/110786889/212139690-37b7d71c-3c48-4046-976f-143d45ba68a5.png)

* Write a small blog or article to install these tools using package managers on Ubuntu and CentOS

For an Linux Operating more then one package managers can be present to install the required packages.
For examples below I have mentioned package managers for Ubuntu and Centos. 

### Jenkins Installation

For Jenkins installation on centos I have followed this official documentations from Jenkins - [Jenkins Installations on Centos](https://www.jenkins.io/doc/book/installing/linux/#red-hat-centos)

While installation I received this error - No Presto metadata available for base Error downloading packages which got resolved after running this command - sudo yum clean all
Here are some screenshots of Jenkins Installations on Centos -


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