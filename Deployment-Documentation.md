## Deploying the Caseworker Parent Portal Application

Mississippi Code Challenge
Environment Setup Guideline Document 

Version <0.1> Status: Review
03 October 2016


	







 
Unisys Confidential
This document is confidential and proprietary to Unisys Corporation.  It is not to be used, reproduced, or disclosed outside Unisys without the written consent of Unisys Corporation.  The information in this document is furnished for use by Unisys support personnel in servicing customer’s equipment, or by a customer under a license agreement with Unisys.





	















 
Contents
1	Introduction	5
2	Prerequisites before Starting installation: -	5
3	Step 1-Java Setup	5
4	Step 2-Install JBoss:	5
4.1	Disabling RestEasy submodule in JBoss Eap 6.4.0: -	6
5	Step 3-Creating and Starting MongoDB schema.	6
6	Step 4 -Pre-Requisite for working with mercurial Using Workbench	8
7	Step 5- Final Deployment	15

 
1	Introduction
This document describes the prerequisites and installation of Unisys DevOps WorkBench 1.0 to a target environment. The target environment taken here is a Windows 2008 R2 server. This document caters to the installation of prerequisites and the Workbench 1.0 application only.

2	Prerequisites before Starting installation: -
There are few prerequisites for installing the DevOps Workbench. Following list of software’s are installed.
a.	Java 8 
b.	MYSQL Server (download here)
c.	Apache Tomcat 8.0 (download here).


3	Step 1-Java Setup
      Set the Java path from Java Path Setup
      Set the following environment variables:

JAVA_HOME= C:\Program Files\Java\jdk1.8.0_60

Path=%JAVA_HOME%\bin;


4	Step 3-Setting up MYSQL Schema.
Application database scripts can be find at \WEB_INF\classes\sql folder in the War File. 
a.	Create CWS Database.
Run the following command to create the database in the MYSQL Command Line to create the database
Command:
	create database CWS.
 


b.	Create user and grant privilege
Run the following command to create the ‘CWS user . 
	CREATE USER 'cws'@'localhost' IDENTIFIED BY 'cws';
 
Run the following command to grant ‘CWS’ user all privileges to CWS database.
	GRANT ALL PRIVILEGES ON cws . * TO 'cws'@'localhost';
 
c.	Creating Schema.
Go command prompt run the below command
	mysql -u {username} -p {databasename} < create-schema.sql
 
d.	Creating metadata.
     Go command prompt run the below command
	mysql -u {username} -p {databasename} < metadata.sql
5	Step 2-Install Apache Tomcat:
Step-1: Double Click apache-tomcat-8.0.37.exe to install apache tomcat.
 

Click Next.
  
Click “I Agree”.


 
Leave the configuration as it and click on “Next”.

 
Leave default the ports configuration as is, provide admin username and password and click “Next”.


 
Configure the JDK or JRE Path and Click On “Next”.

 

Configure the Destination Folder and Click on “Install”.
 

After Installation you should be able to see the “Apache Tomcat 8.0 tomcat8” service as below. If not started “Start” it.

 
 


 

6	Step 5- Final Deployment
Copy the “mscws-portal.war” to <TOMCAT_DIR>\webapps\. 
Restart the server. 
Ping the below URL : http://192.62.156.35:8080/mscws-portal/resources/index.html#/

	
