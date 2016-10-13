# Deployment Procedures
The prototype is deployed in AWS, which  provides a structured way of creating and maintaining infrastructure easily.
AWS provides services that enable the creation, deployment and maintenance of infrastructure in a programmatic, descriptive, and declarative way. We used AWS Console to manage the configuration in an easy and faster manner. In addition, we have used Jenkins as our deployment orchestration tool in which the entire deployment is automated through integration of jobs into a single pipeline. The completion of each job can be monitored manually and a email can be triggered automatically at each logical step of deployment if any issues occur. 

## Deploying the Child Care Provider Search Application to QA Environment

The CI Job in Jenkins (Mississippi_Deploy4QA) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application

Here are the screenshots of the specific configurations in Jenkins.

**Jenkins Configuration for QA Deployment (Mississippi_Deploy4QA)**
![Jenkins Configuration for QA Deployment (Mississippi_Deploy4QA)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/deploy2qa_full.png)


Let us look at the configuration closely:
![QA Deployment build](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/deploy2qa_zoom.png)

The Build step picks up the binary (mscws-portal-api.war) from Nexus repository and the post-build action pushes it to the tomcat server on the QA environment using the manager console over HTTP. The URL and the credentials for Tomcat manager is shown in the image above.


## Deploying the Child Care Provider Search Application to Production Environment (AWS)

The CI Job in Jenkins (Mississippi_deploy2AWS) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP on AWS through the Gateway Server
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application

Here are the screenshots of the specific configurations in Jenkins.

**Jenkins Configuration for AWS Deployment (Mississippi_Deploy2AWS)**
![Jenkins Configuration for AWS Deployment (Mississippi_Deploy2AWS)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/deploy2AWS_full.png)

Let us look at the configuration closely:
![AWS deployment Build steps](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/deploy2AWS_zoom.png)

The Build step picks up the binary (mscws-portal-api.war) from Nexus repository and the post-build action pushes it to the tomcat server on the AWS environment using the manager console over HTTP. The URL and the credentials for Tomcat manager is shown in the image above.

