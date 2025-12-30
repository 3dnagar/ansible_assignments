SPRING3HIBERNATE APPLICATION DEPLOYMENT USING ANSIBLE
====================================================

ASSIGNMENT SCOPE
----------------
The scope of this assignment is **application deployment and server configuration**
using Ansible.


The objective is to deploy a Spring3Hibernate application on an existing Ubuntu
server using Ansible.


PRE-EXISTING ENVIRONMENT
------------------------
- One Ubuntu Linux server already running
- Public IP available
- SSH access using key pair
- Internet connectivity enabled


PROJECT STRUCTURE
-----------------

![Inventory Configuration](screenshots/00_inventory.png)

STEP 1: INVENTORY CONFIGURATION
-------------------------------
An inventory file is created with server connection details.

File: inventory

CONTENT
-------
[web]
34.205.2.72 ansible_user=ubuntu ansible_ssh_private_key_file=/home/ubuntu/mvn2.pem ansible_python_interpreter=/usr/bin/python3 ansible_ssh_common_args='-o StrictHostKeyChecking=no'

Screenshot:
![Inventory Configuration](screenshots/01_inventory.png)


STEP 2: VERIFY ANSIBLE CONNECTIVITY
----------------------------------
Ansible connectivity to the server is verified using ping module.

COMMAND
-------
ansible -i inventory web -m ping

OUTPUT
------
pong

Screenshot:
![Ansible Ping](screenshots/02_ansible_ping.png)


STEP 3: APPLICATION DEPLOYMENT PLAYBOOK
--------------------------------------
The main playbook is used to configure the server and deploy the application.

File: site.yml

Purpose:
- Install required software
- Build application
- Deploy application on Tomcat


STEP 4: UPDATE PACKAGE REPOSITORY
--------------------------------
The apt package cache is updated on the server.

AUTOMATED VIA PLAYBOOK

Screenshot:
![Apt Update](screenshots/03_apt_update.png)


STEP 5: INSTALL REQUIRED PACKAGES
---------------------------------
Required packages are installed on the server.

Packages Installed:
- OpenJDK 11
- MySQL Server
- Maven
- Git
- Apache Tomcat dependencies

AUTOMATED VIA PLAYBOOK

Screenshot:
![Packages Installed](screenshots/04_packages_installed.png)


STEP 6: MYSQL SERVICE VERIFICATION
----------------------------------
MySQL service is ensured to be running and enabled.

AUTOMATED VIA PLAYBOOK




STEP 7: APACHE TOMCAT INSTALLATION
---------------------------------
Apache Tomcat 7.0.108 is downloaded and installed under /opt/tomcat.

AUTOMATED VIA PLAYBOOK

Screenshot:
![Tomcat Installed](screenshots/06_tomcat_installed.png)


STEP 8: TOMCAT SYSTEMD CONFIGURATION
-----------------------------------
Tomcat is configured as a systemd service for proper service management.

AUTOMATED VIA PLAYBOOK


STEP 9: APPLICATION SOURCE CODE CLONE
------------------------------------
Spring3Hibernate application source code is cloned from GitHub.

Repository:
https://github.com/opstree/spring3hibernate

AUTOMATED VIA PLAYBOOK

Screenshot:
![Repository Cloned](screenshots/08_git_clone.png)


STEP 10: APPLICATION BUILD USING MAVEN
--------------------------------------
The application is built using Maven to generate a WAR file.

Build Command Used:
mvn clean package -DskipTests -B

Generated Artifact:
Spring3HibernateApp.war

AUTOMATED VIA PLAYBOOK



STEP 11: WAR DEPLOYMENT TO TOMCAT
--------------------------------
The generated WAR file is copied to Tomcat webapps directory.

Deployment Path:
 /opt/tomcat/apache-tomcat-7.0.108/webapps/

AUTOMATED VIA PLAYBOOK


STEP 12: TOMCAT RESTART
----------------------
Tomcat service is restarted to load the deployed application.

AUTOMATED VIA PLAYBOOK


STEP 13: APPLICATION ACCESS VERIFICATION
----------------------------------------
The deployed application is accessed using a web browser.

URL
---
http://34.205.2.72:8080/Spring3HibernateApp

Screenshot:
![Application UI](screenshots/12_application_ui.png)

Screenshot:
![Application UI](screenshots/13_application_ui.png)


FINAL OUTPUT
------------
- Server configured successfully
- Application built and deployed
- Tomcat running as systemd service
- Application accessible via browser



CONCLUSION
----------
This assignment demonstrates end-to-end automation of application deployment
on an existing Ubuntu server using Ansible, covering configuration, build,
deployment, and verification steps.
