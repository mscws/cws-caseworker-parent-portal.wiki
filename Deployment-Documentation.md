The Parent Portal Application consists of 3 mandatory components. The application requires

1. At least one instance of The CWS Parent Portal UI
2. At least one instance of the CWS Parent Portal API
3. A MySQL database, version 5.5

This guide documents the process to run the mandatory components as a series of tasks. 

### Prerequisites

1. RDP access to the respective environments. The RDP ports will have to be open.
2. Connectivity from the Jenkin CI Server to the deployment target environments.

### Deployment Procedures

## Deploying the Parent Portal Application to QA Environment

The CI Job in Jenkins (Mississippi_Deploy4QA) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application
* Run database delta scripts if included in the build

## Deploying the Parent Portal Application to Production Environment (AWS)

The CI Job in Jenkins (Mississippi_deploy2AWS) performs the following tasks:
* Picks up the latest binaries from Nexus Repository
* Send the updated .war file to the Tomcat manager module over HTTP on AWS through the Gateway Server
* Tomcat manager un-deploy the older version of the application
* Deploy the newer version of the application
* Run database delta scripts if included in the build

