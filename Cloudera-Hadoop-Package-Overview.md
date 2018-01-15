# Overview
Cloudera Package is a single-host, multi-node containers deployment of CDH 5.8 and Cloudera Manager 5.8. It provides 4 nodes ( every node is a docker container ) Cloudera cluster with primary container running Cloudera Manager and other as secondary nodes.

One can also start additional services as separate container apart from the services provided by Cloudera. To know more, check out the **Add-ons** section. 

## CDH
CDH is the most complete, tested, and popular distribution of Apache Hadoop and related projects made available by Cloudera. CDH delivers the core elements of Hadoop – scalable storage and distributed computing – along with a Web-based user interface and vital enterprise capabilities. CDH is Apache-licensed open source and is the only Hadoop solution to offer unified batch processing, interactive SQL and interactive search, and role-based access controls.

To know more about it, please visit [CDH 5.8](https://www.cloudera.com/documentation/enterprise/5-8-x/topics/introduction.html)

## Cloudera Manager and its Packages
Cloudera Manager is an end-to-end application for managing CDH clusters. Cloudera Manager delivering granular visibility into and control over every part of the CDH cluster—empowering operators to improve performance, enhance the quality of service, increase compliance and reduce administrative costs. With Cloudera Manager, you can easily visualize, deploy and centrally operate the complete CDH stack and other managed services. It gives you a cluster-wide, real-time view of hosts and services running; provides a single, central console to enact configuration changes across your cluster; and incorporates a full range of reporting and diagnostic tools to help you optimize performance and utilization.

To know about Cloudera Manager, please visit [Cloudera Manager 5.8](https://www.cloudera.com/documentation/enterprise/5-8-x/topics/cm_intro_primer.html)

One can access the cloudera manager ui at `http://<cloudera-host-ip>:<cloudera-manager-port>`

Go to Appendix B, to see components of Cloudera and their package versions that come predeployed.

#### Note: - Hue UI is accessible at `http://<cloudera-host-ip>:<cloudera-Hue-port>`
