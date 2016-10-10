### Deployment Procedures

## Deploying the Child Care Provider Search Application to QA Environment

The CI Job in Jenkins (Mississippi_Deploy4QA) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application
* Run database delta scripts if included in the build

## Deploying the Child Care Provider Search Application to Production Environment (AWS)

The CI Job in Jenkins (Mississippi_deploy2AWS) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP on AWS through the Gateway Server
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application
* Run database delta scripts if included in the build

