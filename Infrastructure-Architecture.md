We have utilized a hybrid cloud platform for the development of the prototype. We have chosen GitHub as the code repository and used on-premises cloud infrastructure (VMWare) for the continuous integration, test environment, monitoring. The production deployment is on AWS cloud (EC2). 

_**The Unisys MS Child Care Provider Search prototype is hosted within Amazon AWS. We utilize the **_FedRAMP certified Amazon AWS US-WEST-2 _**environment located in a data center in Oregon. We have deployed the prototype across three AWS availability Zones. Availability Zones are isolated regions within the same data center connected by a low latency network fabric. Availability Zones create the ability to continue system operations even in the event of major infrastructure event. Depending on the availability requirements of our production systems, Unisys also has the experience to deploy infrastructure across multiple regions (data centers).**_

The diagram below provides and overview of the infrastructure utilized to support the development and deployment of the working prototype. 

![Infrastructure Diagram](https://github.com/mscws/cws-caseworker-parent-portal/blob/master/cws-parent-portal.wiki/wiki.imgs/infra_diagram.png)

As depicted in the diagram, we have deployed the following environments: 

* Code Repository [GitHub public]
* Continuous Integration Environment (includes server and agents) [on-premises cloud infrastructure]
* Nexus Repository Server [on-premises cloud infrastructure]
* Application and environment monitoring server (Vanda appliance and Nagios) [on-premises cloud infrastructure]
* QA Environment [on-premises cloud infrastructure]
* Production Environment [AWS EC2]

