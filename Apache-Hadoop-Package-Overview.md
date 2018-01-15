# Overview
Apache Hadoop package is a **Big Data as a Service** on a 2 node cluster. Node 1 or the "services host" has specific Hadoop libraries and packages deployed, each inside a separate docker container over a docker swarm cluster. The packages include Hive, Zeppelin, Kafka, Streamsets, Spark, Mysql, and Cassandra. Zeppelin is configured to use Hive, Spark, and Cassandra via interpreters. Node 2 or the "Hadoop host" has YARN as well as single node HDFS deployment.

## Docker Setup
As mentioned earlier, each Hadoop package is in containerized form. For those who are new to containers, it's an operating-system-level virtualization method. It allows different Linux systems using a single Linux kernel. Advantage one gets because of this is each service as an isolated Linux system on the docker host. For more details about docker containers, please visit https://docs.docker.com/

### Docker container networking
In our setup, we use docker overlay networking in swarm mode. Each container comes with pre-assigned static IP. For details on docker overlay network, one can refer to the public documentation at https://docs.docker.com/engine/swarm/networking/

### Port mapping
Port mapping is a technique to bind individual container ports to a port on the local host (see below Figure). In other words, to access a service running inside a docker container or to even ssh to a docker container from outside, port mapping rules need to be defined.

![BigDataLab Apache Hadoop Port Mapping](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Apache_Hadoop_Portmapping.png)

Please refer to the table in Appendix A to know the port mapping rules for the current setup.
If a user intends to ssh into a container, he needs to ssh to the mapped port on the local host. For e.g, Spark master’s container ip is 10.0.7.2 and container’s default ssh port 22 is mapped to host’s 7770 port (Refer to the table). Hence ssh to spark mater by running following CLI.

```sh
sh> ssh root@<services_host_ip> -p 7770
```

or to ssh to container running Hive run following CLI

```sh
sh> ssh root@<services_host_ip> -p 7778
```
### Managing containers
To manage the container cluster, use the CLI “manage_cluster.py” available at
> /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli/

Supported CLIs are: start, stop and list the containers

Prerequisites: Ensure that the container manager(REST server) is up and running. Below is
how to start the container manager REST server.

```sh
sh> cd /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/djangorestserver/dceRestServer/

sh> python manage.py runserver 0.0.0.0:8001
```

#### How to List all containers

```sh
sh> pwd /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli

sh> python manage_cluster.py --list <services_host_ip>
```

#### How to Stop a Container

```sh
sh> pwd /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli

sh> python manage_cluster.py --stop <services_host_ip> <container_name>
```

#### How to Start Container

```sh
sh> pwd /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli

sh> python manage_cluster.py --start <services_host_ip> <container_name>
```

##### **Note**: ​It may take some time for the services to get started inside the container.

## Hadoop Setup
The cluster comes pre-deployed with Hadoop​ ​2.7.4​ running on a single node ("Hadoop host" mentioned in the figure) in a pseudo-distributed​ ​mode​.

For details about Hadoop​, visit http://hadoop.apache.org/

### Hadoop Host Setup Details
* OS: Ubuntu 16.04 LTS (xenial)
* 16 vCPU cores
* 32 GB memory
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
