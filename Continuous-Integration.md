Continuous integration is a critical supporting tool for agile development. Rapid build and deploy is foundational to sprint velocity and staff efficiency. A high level overview of our continuous integration and deploy process is provided below:
**Stage 1: Build, Unit Test and Code Coverage**
![Stage 1: Build, Unit Test and Code Coverage](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Build_UT_Coverage.png)

**Stage 3a: Upload to Nexus Repository**
![Stage 3a: Upload to Nexus Repository](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Nexus_Upload.PNG)

**Stage 3b: View of Nexus Repository**
![Stage 3b: View of Nexus Repository](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Nexus_Repo.png)

**Stage 4: Deploy to QA Environment**
![Stage 4: Deploy to QA Environment](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/QA_Deploy.PNG)

**Stage 5: Run automated Tests (Selenium)**
![Stage 5: Run automated Tests (Selenium)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/Selenium_Test.png)

**Stage 6: Deployment to Production (Amazon Web Services - EC2)**
![Stage 6: Deployment to Production (Amazon Web Services - EC2)](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/prod_deploy.png)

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

As evidence of our use of continuous integration for build, test and deploy we have included the screenshots below of our continuous integration automation which was an important part of completing the prototype in our 15 day development period. 

Jenkins Dashboard![Jenkins Dashboard](https://github.com/taborda-cws-prototype/cws-parent-portal/blob/master/designs/JenkinsMainConsole.png)

Jenkins API Build![Jenkins API Build Console](https://github.com/taborda-cws-prototype/cws-parent-portal/blob/master/designs/JenkinsAPIConsole.png)

Jenkins UI Build![Jenkins API Build Console](https://github.com/taborda-cws-prototype/cws-parent-portal/blob/master/designs/JenkinsUIConsole.png)

Jenkins Deploy![Jenkins Deploy Console](https://github.com/taborda-cws-prototype/cws-parent-portal/blob/master/designs/JenkinsDeploy.png)