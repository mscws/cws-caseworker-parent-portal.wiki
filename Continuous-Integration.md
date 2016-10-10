Continuous integration is a critical supporting tool for agile development. Rapid build and deploy is foundational to sprint velocity and staff efficiency. A high level overview of our continuous integration and deploy process is provided below:

**Stage 1: Build, Unit Test and Code Coverage**
![Stage 1: Build, Unit Test and Code Coverage](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Build_UT_Coverage.png)

**Step 2a: Run code analysis (SonarQube)**
![Step 2a: Run code analysis (SonarQube)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Step-sonar.PNG)

**Step 2b: SonarQube Report**
![Step 2b: SonarQube Report](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/SonarQube.PNG)

**Stage 3a: Upload to Nexus Repository**
![Stage 3a: Upload to Nexus Repository](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Nexus_Upload.PNG)

**Stage 3b: View of Nexus Repository**
![Stage 3b: View of Nexus Repository](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Nexus_Repo.png)

**Stage 4a: Deploy to QA Environment**
![Stage 4a: Deploy to QA Environment](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/QA_Deploy.PNG)

**Stage 4b: QA Instance**
![Stage 4b: QA Instance](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/QA_Instance.PNG)

**Stage 5a: Run automated Tests (Selenium)**
![Stage 5a: Run automated Tests (Selenium)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Selenium_Test.png)

**Stage 5b: Selenium Results**
![Stage 5b: Selenium Results](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/selenium-result.PNG)

**Stage 6a: Deployment to Production (Amazon Web Services - EC2)**
![Stage 6a: Deployment to Production (Amazon Web Services - EC2)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/prod_deploy.png)

**Step 6b: Production Instance**
![Step 6b: Production Instance](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Production_Instance.PNG)

* Jenkins polls GitHub (the code repository) on a regular basis for commits
* Jenkins retrieves application code (API, UI) and performs automated builds and unit testing
* Post unit test, a code quality and coverage scan is performed
* The build artifacts are uploaded to the binary repository (Nexus)
* The binaries are then deployed to a test environment. This includes any database updates if included in the changes
* Automatic functional tests are performed in the test environment
* If builds pass test validation Jenkins deploys the new application version to the production environment (AWS)

**Here is a image showing the complete pipeline:**

![The complete pipeline](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/CI_CD_Pipeline.PNG)

Jenkins maintains a manifest of build history. Detailed information on the results of builds and tests is maintained in the underlying tools.

As evidence of our use of continuous integration for build, test and deploy we have included the screenshots below of our continuous integration automation which was an important part of completing the prototype in our 10 day development period.

**Monitoring Dashboard**
![Monitoring Dashboard](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/monitoring01.PNG)

**Monitoring Graphs**
![Monitoring Graphs](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/monitoring02.PNG)

