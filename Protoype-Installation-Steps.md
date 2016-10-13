# Protoype Installation Steps
### Prerequisite Softwares
  There are few prerequisites for installing the Mississippi Vendor Challenge Prototype. 
  Following list of software’s are installed.
* Java 8  
* MySQL Server
* Apache Tomcat 8.0 [download](http://apache.mirrors.hoobly.com/tomcat/tomcat-8/v8.0.37/bin/apache-tomcat-8.0.37.exe)
* Apache Maven 3.3.9 [download](http://redrockdigimark.com/apachemirror/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip) 

### Setup Java Path Variables
 Create following environment variable in your computer. 

`JAVA_HOME= C:\Program Files\Java\jdk1.8.0_60` 

`Path=%JAVA_HOME%\bin;`

### Setting up MySql Schema
Application database scripts can be find at \WEB_INF\classes\sql folder in the War File.

1.  Create CWS Database.

    Run the following command to create the database in the MYSQL Command Line to create the database.

    `create database cws`.

2. Create user and grant privilege.

    Now we will create 'cws' user with 'cws' as password by running the below command.

   `CREATE USER 'cws'@'localhost' IDENTIFIED BY 'cws'`

3.  Run the following command to grant ‘CWS’ user all privileges to 'CWS' database.
     
    `GRANT ALL PRIVILEGES ON cws. * TO 'cws'@'localhost'`

4.  Create database tables required for the application.
    
    `mysql -u cws -p cws < create-schema.sql`
     
     When you run above command , this will prompt for password. Type password provided in step 2.

5. Creating metadata in the tables.
    
   Run the below command for importing the metadata.

   `mysql -u cws -p cws < metadata.sql`

    When you run above command , this will prompt for password. Type password provided in step 2.

### Installing Maven & setting the environment variables.

  Download apache maven 3.3.9 from the download link provided in prerequistes section.
  UnZip the zip file in a folder (ex : c:\maven)
  
  Configure the following environment variables : 

 `SET MAVEN_HOME=c:\maven\apache-maven-3.3.9`

  `SET PATH=%PATH%;%MAVEN_HOME%\bin`

### Compiling and creating war file

1. Checkout code
    
   Import the git bundle which was uploaded.You will see the following source structure.

2. Compiling the code
    
   Go to git source directory where you have imported the code. Go to "mscws-portal-api" folder and 
   open command prompt.
   
   Run the following maven command to create the package.

       `mvn clean install -DskipTest`

   On successful build you will find a 'mscws-portal-api-0.0.1-SNAPSHOT.war' file in `target` folder.

### Installing Apache tomcat
 
1. Double Click apache-tomcat-8.0.37.exe to install apache tomcat.
2. You will see the "Welcome" screen,Click Next.
3. You will get the "License Agreement" screen, Click “I Agree”.
4. You will get "Choose Components" screen,Leave the configuration as it and click on “Next”.
5. You will get the "Configuration" screen ,Leave default the ports configuration as is, provide admin username and   password and click “Next”.
6. You will get "Java Virtual Machine" screen ,Configure the JDK or JRE Path and Click on “Next”.
7. You will get "Choose Install Location" screen,Configure the Destination Folder and Click on “Install”.
8. After Installation you should be able to see the “Apache Tomcat 8.0 tomcat8” service as below. If not started “Start” it.

### Deployment

Copy the “mscws-portal-api-1.0.0-SNAPSHOT.war” from `git\cws-caseworker-parent-portal\mscws-portal-api\target\` to   `<TOMCAT_INSTALLATION_DIRECTORY>\webapps\`. Restart the server. 

Ping the below URL: 

 `http://<host>:<port>/mscws-portal-api-1.0.0-SNAPSHOT/resources/index.html#/`

For example: 

  `http://localhost:8080/mscws-portal-api-1.0.0-SNAPSHOT/resources/index.html#/`


