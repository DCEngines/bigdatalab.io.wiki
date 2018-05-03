# Overview
Apache Hadoop package is a **Big Data as a Service** on a 2 node cluster.  Node1 or the "services host" has a standard hadoop libraries and packages deployed, each inside a separate docker container. The packages include Hive, Zeppelin, Kafka, Pig, Spark, Mysql and Cassandra. Zeppelin comes preconfigured to use Hive, Spark and cassandra via notebook interface. Node1 also acts as Yarn slave. Node 2 or the "Hadoop host" has YARN(both master & slave) as well as single node HDFS. Docker is installed on each node.The CM-ui server runs on one of the containers on the ServicesHost. With UI, the user can deploy, manager and administer docker container(s) running on the two hosts. By default, both the hosts are accessible via UI as Endpoints.

## Docker Setup
As mentioned earlier, each Hadoop package is in containerized form. For those who are new to containers, it's an operating-system-level virtualization method. It allows different Linux systems using a single Linux kernel. Advantage one gets because of this is each service as an isolated Linux system on the docker host. For more details about docker containers, please visit https://docs.docker.com/

### Docker container networking
In our setup, we use docker overlay networking in a swarm mode. Each container comes with pre-assigned static IP. For details on docker overlay network, one can refer to the public documentation at https://docs.docker.com/engine/swarm/networking/

### Port mapping
Port mapping is a technique used to bind individual container ports to a port on the local host (see below Figure). In other words, to access a service running inside a docker container or to even ssh to a docker container from outside,Docker port mapping rules need to be defined.

![BigDataLab Apache Hadoop Port Mapping](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Apache_Hadoop_Portmapping.png)

Please refer to the table in Appendix A to know the port mapping rules for the current setup.
If a user intends to ssh into a container, he needs to ssh to the mapped port on the local host. For e.g, Spark master’s container ip is 10.0.7.11 and container’s default ssh port 22 is mapped to host’s 7770 port (Refer to the table). Hence ssh to spark mater by running following CLI.

```sh
sh> ssh root@<services_host_ip> -p 7770
```
## Hadoop Setup
The cluster comes pre-deployed with Hadoop​ ​2.7.4​ running on a single node ("Hadoop host" mentioned in the figure) in a pseudo-distributed​ ​mode​.

For details about Hadoop​, visit http://hadoop.apache.org/

### Hadoop Host Setup Details
* OS: Ubuntu 16.04 LTS (xenial)
* 8 vCPU cores
* 12 GB memory
* 1 TB hdd

Hadoop host comes with pre-populated configuration files viz. yarn-site.xml, hdfs-site.xml,
core-site.xml and mapred-site.xml. Appendix B lists these files.

**HDFS​ ​Namenode​ ​IP**​: `<hadoop-host-ip>` (IP of the Hadoop host of your setup)

**HDFS​ ​url**​: `http://<hadoop-host-ip>:9000`

### Hadoop Resources
* **ResourceManager(scheduler)​**: 
  * Max Core Allocation: 2 vCPU cores
  * Max Mem Allocation : 8192 mb
* **NodeManager​**: 
  * Max Core Allocation : 2 vCPU cores
  * Max Mem Allocation : 4096 mb
