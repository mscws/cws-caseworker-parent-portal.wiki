# Deployment Procedures
Deploy the prototype on an Infrastructure as a Service (IaaS) or Platform as Service (PaaS) provider with
4.5.1.3.1. the ability to easily manage the configuration.
4.5.1.3.2. the ability to monitor the deployment and be alerted on issues.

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

The Build step picks up the binary (mscws-portal-api.war) from Nexus repository and the post-build action pushes it to the tomcat server on the QA environment using the manager console over HTTP. The URL and the credentials for Tomcat manager is shown in the image above.

