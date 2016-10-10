#U.S. Digital Services Playbook 
Per the RFP, we followed all of the applicable playbook plays for the prototype. 

## Play 1: Understand what people need
**Checklist** |**What we did**
:------------- |:-------------
Early in the project, we identified parents who have children of varying ages and have requirement of placing their children at care centers. The design team spent time with them trying to understand the way they currently search for and then select the care providers. We showed them paper sketches of interfaces to understand what patterns do they find easiest to use.  | We met with 10 Mississippi parents (hereto forth recognized as research participants) that represented the initial anticipated audience types based on the information provided in the RFP and gathered in the September 9th Case Worker Conference. Additionally, we gathered information directly from Case Workers representative of another user segment who participated in the conference.
Use a range of qualitative and quantitative research methods to determine people’s goals, needs, and behaviors; be thoughtful about the time spent | Our user researcher conducted quantitative research through surveys and qualitative research by conducting 1:1 and group interviews with our research participants. Our research elicited information about their preferences, habits, expectations for easy-to-use systems, and their current and historical child care needs. The user researcher used this information to identify target audiences and their goals/needs/behaviors.   
Test prototypes of solutions with real people, in the field if possible |Our user researcher facilitated a walkthrough of an early wireframe prototype to elicit feedback and also asked our research participants to test and communicate their experience using our low fidelity prototype.  
Document the findings about user goals, needs, behaviors, and preferences |As a part of our quantitative research, the team used the Survey Monkey to generate online surveys and identify data trends. During our human centered design phase for ideation, we conducted 1:1 and group workshops with target user groups and gathered feedback on their goals, needs, preferences and behaviors.
Share findings with the team and agency leadership |	Feedback from users  was captured and used to refine the interaction patterns of prototype. They were also posted to the GitHub repository.
Create a prioritized list of tasks the user is trying to accomplish, also known as "user stories"	| The product owner developed user stories from the feedback gathered during the findings/research phase. These were used to form the prioritized product backlog. 
As the digital service is being built, regularly test it with potential users to ensure it meets people’s needs |	Periodic user testing of wireframes, early functioning prototypes, and iteration increments was conducted. We used low and high fidelity prototypes iteratively, with testing between iterations. 
**Key Questions** |**Answers**
Who are your primary users?	| Parents interacting with Child Protective Services (CPS) who are eligible for subsidized child care services as identified by the Department of Early Childhood Care & Development. CPS Workers may also conduct searches on behalf of the parents. User accounts are not required to access and use the search portal.    
What user needs will this service address? |	Provide tools for parents and/or CPS workers to easily identify child care resources.
Why does the user want or need this service? |	The search page empowers eligible parents (or CPS workers acting on their behalf) to select quality child care that meets the needs of their family.
Which people will have the most difficulty with the service? | People with little or no experience of using browser or mobile based applications.
Which research methods were used? | Qualitative - 1:1 and group interviews, focus groups. Quantitative – Online survey, telephone interviews.
What were the key findings? | Functionality was more important than flair. Users wanted the search page to provide details (e.g. available hours, capacity, quality rating) that would help them immediately narrow down their search results. Additionally, they wanted to attain information (contact info, appointment schedule) from the search that would allow easy communication with the provider.  
How were the findings documented?  | Surveys, design notes and user stories. Additionally, research participants were given the ability to provide comments directly in the prototype tool (Balsamiq) or inline comments in the PDF presentation provided to them. The User researcher compiled the feedback and published to the project's GitHub repository.
How often are you testing with real people? | Every 2 or 3 days on this engagement.

## Play 2: Address the whole experience, from start to finish
**Checklist** |**What we did**
:------------- |:-------------
Understand the different points at which people will interact with the service – both online and in person |We received input from our research participants, regarding how parents typically find and evaluate child care providers both online and in person.  
Identify pain points in the current way users interact with the service, and prioritize these according to user needs | 	Our research participants were unaware of any online child care search tool. They indicated that all forms of communications and information gathering were performed via face-to-face interactions. The lack of online information leads to useless travel to child care center that do not met the need of their children and causes unnecessary delays in finding suitable providers. 
Design the digital parts of the service so that they are integrated with the offline touch points people use to interact with the service | One example is our inclusion of booking appointment/email functionality for direct communication to the child care providers.
**Key Questions** |**Answers**
What are the different ways (both online and offline) that people currently accomplish the task the digital service is designed to help with? | Our research participants indicated that they typically will leave voicemail messages with the child care providers and, due to child care providers focusing attention to children under their care), would not receive immediate return calls, or would receive return calls at inconvenient hours. This forces the research participants to physically visit the child care provider to gather sufficient information in making a child care decision. The hope is that email functionality, along with details such as capacity, available hours and acceptance criteria, streamline the interaction between the parents and the providers.
Where are user pain points in the current way people accomplish the task? | Time delays in communications; lack of readily available information related to the provider.
Where does this specific project fit into the larger way people currently obtain the service being offered? | The project modernizes a communication channel between parents and child care providers.
What metrics will best indicate how well the service is working for its users? | User feedback; user satisfaction; child care placement figures.


## Play 3: Make it simple and intuitive
**Checklist** |**What we did**
:------------- |:-------------
Use a simple and flexible design style guide for the service. Use the U.S. Web Design Standards as a default | 	We implemented a simple, responsive and accessible online Design Style Guide (DSG) using bootstrap, html and css. As the style and layouts evolved through the iterations and feedback loops with users, the guide was automatically updated.
Use the design style guide consistently for related digital services | 	The style guide html and css are intended to be utilized by other related applications.
Give users clear information about where they are in each step of the process | We used persistent navigation to home on the top header and a clear title on the page to provide user a semblance to which section of application they are in at any given stage.The pages like Basic Search, Results page, Understanding Quality Star Ratings, etc. By virtue of this conventional, the system state is easily conveyed to the user 
Follow accessibility best practices to ensure all people can use the service | The design team referenced WCAG 2.0  recommended guidelines to improve  accessibility for the application. The visual elements have been provided with alternate text. The form layout was consciously designed to easy for a text reader application. The application currently doesn’t have any time based media which require accessibility based provisions.
Provide users with a way to exit and return later to complete the process | Our application does not have multi-step processes, but the application shows the current status each time the user logs back in.We provided save draft/edit wherever it was applicable
Use language that is familiar to the user and easy to understand | Our user testing pointed out words that we initially used that were unclear to non-technical users. This feedback was used to change the wording in subsequent iterations.
Use language and design consistently throughout the service, including online and offline touch points | As the CPS agency letterhead consistently displays their logo, we prominently displayed the MDHS logo on the application.
**Key Questions** |**Answers**
What primary tasks are the user trying to accomplish? | Search, select suitable providers and communicate with them to place children with them
Is the language as plain and universal as possible? | Our user testing verified that we employed plain language.
What languages is your service offered in? | Our prototype is currently implemented in English, but our framework can easily leverage online translation services and tools to meet the requirement of any standard International language
If a user needs help while using the service, how do they go about getting it? | Our prototype layout uses the right column for displaying contextual help. This is persistently visible on almost all pages.
How does the service’s design visually relate to other government services? | We incorporated digital services playbook methods and standards as specified for US govts for developing the prototype.


## Play 4: Build the service using agile and iterative practices
**Checklist** |**What we did**
:------------- |:-------------
Ship a functioning “minimum viable product” (MVP) that solves a core user need as soon as possible, no longer than three months from the beginning of the project, using a “beta” or “test” period if needed	 | We focused on the MVP and placed the remaining stories in the icebox (low-priority backlog)
Run usability tests frequently to see how well the service works and identify improvements that should be made	| We incorporated usability tests frequently at each sprint review and often mid-sprint with users.
Ensure the individuals building the service communicate closely using techniques such as launch meetings, war rooms, daily standups, and team chat tools | Our team collaborated via Skype Meetings and Lync. Our daily scrum meetings were facilitated via Skype and were kept to 15 minutes. 
Keep delivery teams small and focused; limit organizational layers that separate these teams from the business owners | Our team comprised of 2 developers (front-end and back-end), one Agile Coach / Scrum Master, one User Researcher/Usability Tester, one Tech Writer and the Product Manager
Create a prioritized list of features and bugs, also known as the “feature backlog” and “bug backlog”	| Our Product Manager developed and prioritized user stories in the product backlog. 
Use a source code version control system | We utilized GitHub for our source code repository. 
Give the entire project team access to the issue tracker and version control system | All team members had access to Pivotal Tracker and GitHub.
Use code reviews to ensure quality | Frequent code reviews were conducted amongst development team members.
**Key Questions** |**Answers**
How long does it take for a production deployment? | Our automated continuous integration pipeline (Jenkins) completes a build/deploy cycle within minutes.
Which version control system is being used? | GitHub
How are bugs tracked and tickets issued? What tool is used? | Pivotal Tracker
How is the feature backlog managed? What tool is used? | The feature backlog is managed during the Product Backlog Refinement meeting. This is a workshop or series of workshops where the top priority backlog items are discussed and analyzed. Techniques such as User Stories and Lean Requirements are used to bring items to meet the Definition of Done. Pivotal Tracker.
How often do you review and re-prioritize the feature and bug backlog? | We conduct Product Backlog Refinement meetings twice a week on Tuesdays and Thursdays for about 2 hours per meeting.
How do you collect user feedback during development? How is that feedback used to improve the service?	| Notes taken during focus group sessions and via the feedback feature in the JustInMind prototyping tool. Demoing the product to end users affords you the opportunity to capture their feedback in either new features/user stories, making appropriate changes to existing user stories or removing existing features/user stories.
At each stage of usability testing, which gaps were identified in addressing user needs?	| Users identified inefficiencies and confusing paths in the early workflow design. Subsequent iterations improved that flow, and user testing verified the changes were effective.


## Play 6: Assign one leader and hold that person accountable
**Checklist** |**What we did**
:------------- |:-------------
A product owner has been identified | Christopher Cox was identified as the product owner
All stakeholders agree that the product owner has the authority to assign tasks and make decisions about features and technical implementation details | Christopher was assigned as leader and given authority, responsibility, and accountability for the quality of the prototype.
The product owner has a product management background with technical experience to assess alternatives and weigh trade-offs | Christopher has over 21 years working in the public sector with the government. He has spent the last 12 years focus on technical and product management implementing and managing product development engagements.
**Key Questions** |**Answers**
Who is the product owner?	| Christopher Cox
What does it take for the product owner to add or remove a feature from the service? | Christopher prioritized work through product backlog grooming and sprint planning. 

## Play 7: Bring in experienced teams
**Checklist** |**What we did**
:------------- |:-------------
Member(s) of the team have experience building popular, high-traffic digital services | Most of our team members have been implementing high-traffic and mission-critical digital services across multiple projects.
Member(s) of the team have experience designing mobile and web applications | Our Visual Designer and Front End Web Developers have experience designing and implementing modern, responsive mobile and web applications.
Member(s) of the team have experience using automated testing frameworks | Our team members have implemented many projects using automated testing frameworks.
Member(s) of the team have experience with modern development and operations (DevOps) techniques like continuous integration and continuous deployment | Our team members have implemented many projects using modern development and DevOps techniques including continuous integration and continuous deployment.
Member(s) of the team have experience securing digital services | Our team members have implemented many projects implementing modern security frameworks, such as SAML and OAuth.

## Play 8: Choose a modern technology stack
**Checklist** |**What we did**
:------------- |:-------------
Choose software frameworks that are commonly used by private-sector companies creating similar services | We selected modern open source frameworks and tools (Angular.js, Bootstrap, Java, Jackson, Hibernate ORM, MySQL). 
Whenever possible, ensure that software can be deployed on a variety of commodity hardware types| Our prototype is deployed on Tomcat server that runs seamlessly on Windows/Linux - it will deploy the same on a variety of hardware platforms. The UI was developed and tested to work on multiple devices using a responsive design.
Ensure that each project has clear, understandable instructions for setting up a local development environment, and that team members can be quickly added or removed from projects | We developed clear and understandable setup and deployment instructions. The deployment process is fully automated using DevOps tools such as Jenkins.
Consider open source software solutions at every layer of the stack | Our entire application stack is open source. 
**Key Questions** |**Answers**
What is your development stack and why did you choose it? | Our development stack is comprised of the following: Bootstrap v3.3.7, Javascript, Angular.js v1.5.8, jQuery v3.1.1, NgMap v1.17.3, angular-input-stars-directive v1.5.5, eonasdan-bootstrap-datetimepicker v4.17.42, Web Server – Tomcat 8.5.5, Java 8.0, spring-data-rest-webmvc v2.5.2, Hibernate ORM v4.2.4.FINAL, mySQL Version 5.5.52, JUnit 4, Selenium v2.53. DevOps Tools: GitHub, Jenkins, Nexus, SonarQube, Cobertura.
Which databases are you using and why did you choose them? | We selected MySQL Version 5.5.52 due its open source licensing. We selected to utilize a RDBMS as this data structure is conducive for both application functions and reporting needs. 
How long does it take for a new team member to start developing? | Less than an hour.

## Play 9: Deploy in a flexible hosting environment
We deployed to Amazon Web Services (AWS), which supports all of these aspects.

**Checklist** |**What we did**
:------------- |:-------------
Resources are provisioned on demand | Resources are provisioned in our IaaS through a console and API.
Resources scale based on real-time user demand | Through the use of the AWS load balancer auto-scaling to meet real-time user demand can be configured. 
Resources are provisioned through an API | Our continuous integration automation can be integrated with AWS API for provisioning and configuration.
Resources are available in multiple regions| Our prototype application is deployed in an AWS environment in Oregon. The data center has access points in numerous locations across the United States for WAN performance. In an actual production deployment resources can be deployed to multiple regions (data center) depending on availability requirements.
We only pay for resources we use | Our environment costs are based on per hour metering. Resources can be quickly scaled up or down depending on operating and development environment needs.
Static assets are served through a content delivery network | We did not configure a content delivery network (CDN) for the prototype due to the low user load. Amazon AWS provides for the deployment of a CDN through its numerous edge network points.
Application is hosted on commodity hardware| AWS utilizes an underlying commodity hardware based infrastructure. 
**Key Questions** |**Answers**
Where is your service hosted? | The prototype is hosted in Amazon Web Services (AWS) US-WEST (Oregon) data center.
What hardware does your service use to run? | As IaaS consumers are abstracted from the underlying hardware, AWS utilizes engineered infrastructure based on commodity servers.
What is the demand or usage pattern for your service? | TBD in future sprint(s)
What happens to your service when it experiences a surge in traffic or load? | In an actual production environment, we would configure auto-scaling to add server during a surge and remove them as workload is reduced.
How much capacity is available in your hosting environment? | AWS provides an extremely large capacity within each region (data center). Large scale applications (e.g. NetFlix) utilize AWS. Amazon also provides for scalability by deploying application across regions.
How long does it take you to provision a new resource, like an application server? | A new resource can be provisioned within a few minutes.
How have you designed your service to scale based on demand? | AWS monitoring triggers auto-scaling when predetermined thresholds are reached.
How are you paying for your hosting infrastructure (e.g., by the minute, hourly, daily, monthly, fixed)? | Metered by the hour.
Is your service hosted in multiple regions, availability zones, or data centers? | Multiple availability zones: US-WEST-2B & US-WEST-2C
In the event of a catastrophic disaster to a data center, how long will it take to have the service operational? | A single data center outage will not affect the operation of the application.
What data redundancy do you have built into the system, and what would be the impact of a catastrophic data loss? | Our MySQL database can be replicated across AWS Availability Zones via the Relational Database Services. Failure of a single Availability Zone does not affect system availability or create data loss.
How often do you need to contact a person from your hosting provider to get resources or to fix an issue? | Resources are provisioned through a self-service portal and auto-scaling. Fix support support is available as needed, but has not been necessary in our experience.

## Play 10: Automate testing and deployments 
**Checklist** |**What we did**
:------------- |:-------------
Create automated tests that verify all user-facing functionality | We developed unit tests for all features and use JUnit 4. The unit tests are run automatically as part of the continuous integration. We also implemented Selenium based functional tests included as part of our automated deployment process. 
Create unit and integration tests to verify modules and components | Both automated unit and integration tests are included in our continuous integration process (Jenkins). 
Run tests automatically as part of the build process | Jenkins automatically executes unit and integration tests as part of the build process.
Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques	| Jenkins automatically deploys successful builds.
Conduct load and performance tests at regular intervals, including before public launch	| In an actual production project, we would incorporate performance/load testing in our continuous integration pipeline.
**Key Questions** |**Answers**
What percentage of the code base is covered by automated tests? | Automated testing covers major features and business processes within the application. In an actual production effort, we would create additional automated tests to address more complex testing scenarios. Our Agile based practice used on projects incrementally expands our library of tests over time.
How long does it take to build, test, and deploy a typical bug fix? | All of the identified activities can be completed within a few minutes.
How long does it take to build, test, and deploy a new feature into production?| Within one two week sprint.
How frequently are builds created?	Each commit; Many times each day | Many times each day. Over our 15 day development cycle we completed over 120 builds.
What test tools are used?	| Junit 4; Selenium.
Which deployment automation or continuous integration tools are used? | Jenkins
What is the estimated maximum number of concurrent users who will want to use the system| Targeting 200 for prototype purposes.
How many simultaneous users could the system handle, according to the most recent capacity test? | Due to the nature of the project, we did not conduct performance/load testing. In an actual production project we incorporate performance/load testing into our continuous integration pipelines. Our application is deployed over multiple virtual servers and will scale beyond the anticipated load generated during the prototype evaluation.
How does the service perform when you exceed the expected target usage volume? Does it degrade gracefully or catastrophically?	| Our infrastructure architecture supports auto-scaling of the underlying servers. Additionally, thresholds are in place to preserve a percentage of capacity during rolling deployments of the application.
What is your scaling strategy when demand increases suddenly| When AWS monitoring detects demand has hit predetermined threshold, triggers AWS to scale up more capacity.



## Play 13: Default to open
**Checklist** |**What we did**
:------------- |:-------------
Ensure that data from the service is explicitly in the public domain, and that rights are waived globally via an international public domain dedication, such as the “Creative Commons Zero” waiver | Data from our prototype is not proprietary.
Ensure that we maintain the rights to all data developed by third parties in a manner that is releasable and reusable at no cost to the public | The State owns all software developed by Unisys as part of this prototype.
When appropriate, publish source code of projects or components online | The source code and artifacts are provided in GitHub.
**Key Questions** |**Answers**
How are you collecting user feedback for bugs and issues? | We provided a "Report Bugs or Issues" link in the prototype with the contact person's mobile # and email capability for any issues with the prototype or the documentation. To be implemented in future sprint(s)
