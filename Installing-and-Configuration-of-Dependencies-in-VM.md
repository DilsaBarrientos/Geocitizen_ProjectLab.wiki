Welcome to Installing 
***

This section is divided into in:

1. First Installing VM of linux It is recommended to install the virtual machine VirtualBox, M Player or the one you prefer. 

1.1 clone repositorio [Geocitizen_ProjectLab](https://github.com/DilsaBarrientos/Geocitizen_ProjectLab) 

2. Second installing Java JDK 11 in VM, please see below in new terminal use the below command:

`sudo apt update`

`sudo apt install openjdk-11-jdk`

`java -version`

2.1 **Installing Maven 3.6.4**

`sudo apt update`

`sudo apt isntall maven`

`mvn -version`

3. **Installing PostgreSQL**

`sudo systemctl start postgresql`

`sudo systemctl enable postgresql`

_check_

  sudo systemctl status postgresql

4. **Installing Tomcat 9x**

`sudo apt install tomcat9`

`sudo systemctl start tomcat9`

`sudo systemctl enable tomcat9`

4.1 **In this step we configuration the user and password in Tomcat9**

enter the file etc/tomact9/tomcat-users.xml 
 
using the nano command in the terminal edit the file and insert:
  <tomcat users>
 
`<role rolename= "manager-gui/>`

`<user username="manager"`

`password="P4sw0rd roles="manager-gui"/>`

`</tomcat-users>`

After press ctrl+o and ctrl+x,  after insert in the terminal 

`sudo systemctl restart tomcat9`

5. configure environment variables and scripts, The set_env.sh file is created with the following contents:

`#!bin/bash`

`export EMAIL="tu_email@example.com"`

`export PASSWORD="SVTM"`

After execute it is:

`source set_envi.sh`

6. database configuration

`sudo systemctl start postgresql`

`sudo -u postgresql psql`

In the #postgresql enter:

` CREATE DATABASE ss_demo_1;`

 `CREATE USER postgres WITH`

 `PASSWORD 'Postgres';`

 `GRANT ALL PRIVILIGES ON DATABASE`

 `ss_demo_1 TO postgres;`

`\q`











  





