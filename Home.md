# Welcome to the BigDataLab

Setting up Hadoop cluster can be a daunting task. Managing the Hadoop cluster, networks and storage infrastructure would be cumbersome. BigDataLab provides a container based Hadoop big data as a service. We provide single click install ability of popular Big Data Hadoop stacks such as Cloudera CDH, Hortonworks HDP and plain vanilla apache in a Dockerized environment, It comes with an easy to use Docker Management UI. A user can deploy, manage and administer containers without indulging with complex Docker CLIs. BigDataLab provides a Run-It-Yourself environment and comes with standard and pre-configured Hadoop libraries and packages. A user gets ready to run dev/test environment for doing ad-hoc big data analysis. A user can develop POC(Proof Of Concept) or simply start learning and experimenting with Hadoop.

BigDataLab software consist of three major components:

* #### Docker ####
Each Big Data package is in containerized form. For those who are new to containers, it's an operating-system-level virtualization method. Containers have self-contained execution environments—with their own, isolated CPU, memory, block I/O, and network resources—that share the kernel of the host operating system. Since the kernel of the host operating system is shared, containers are lightweight compared to VMs. For more details about Docker containers, please visit https://docs.docker.com/

* #### Container Management UI(CM-ui) ####
CM-ui is an easy to use Docker container management web UI. The web UI allows user to deploy, manage and administer  containers, images, and networks.

* #### App Templates ####
App templates contains pre created docker images for apache hadoop,spark,mysql,cassandra and so on, to see list of app templates , please visit to CM-ui "App Templates" section.
App templates are used to deploy required package in a docker container.It's a self service,one click deployment and on demand model.


## Packages
Currently, we offer two separate packages:
1. Apache Hadoop Package.
2. Cloudera Hadoop Package.
3. Hortworks HDP Package
### Apache Hadoop Package
* [Docs](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-Hadoop-Package)
* [Sample Applications](https://github.com/DCEngines/BigDataLab.io/wiki/Sample-Applications)
* [Videos](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Videos)

### Cloudera Hadoop Package
* [Docs](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package)
* [Sample Applications](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Sample-Apps)
* [Videos](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Videos)

### Hortworks HDP Package
* #### Coming Soon.... ####

## Ask for Help
   If you run into any issues, 
   
   Go to our Slack Group [BigDataLab.io](https://join.slack.com/t/bigdatalab-pune/shared_invite/enQtMjk2NTc4NjIzNzQ2LTk2MDBkMmZlNjA3MzZhNjlmZWQ1Y2NlOGJjMjIwZWRjZGQ3MmZhYjdhMGIwYTdlZjFhZTQ3ODFlMzlhNjdhMDg).

   Or, Mail us at bdl-support@dcengines.net
## Website
   Check out our website at [bigdatalab.io](http://bigdatalab.io/).