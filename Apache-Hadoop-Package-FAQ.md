# FAQ

## General FAQ
### Q) What is BigDataLab?
BigDataLab is a publicly hosted big data as a service. We provide most standard Hadoop libraries and packages, pre-configured, in Run-It-Yourself environment over a docker swarm cluster. A user doesn’t need to tackle Docker infrastructure & plumbing challenges. It's a ready sandbox dev/test environment for doing ad-hoc big data analysis with Hadoop/Apache Spark.

Currently, we offer two separate packages
1. 2 node Apache Hadoop cluster.
2. Single node Cloudera Hadoop (version 5.8) setup.

Refer to BigDataLab wiki for more information.

### Q) What all I get if I purchase Apache Hadoop package?
You will get a 2 node cluster.  One node is known as "Services Host" and the other, termed "Hadoop Host". The "Services Host" has standard Hadoop libraries and packages deployed, each inside a separate docker container. The packages include Hive(2.3.0), Zeppelin(0.7), Kafka(0.10), Streamsets(2.6.0), Spark(2.1), MySQL(5.7) and Cassandra(3.0). Zeppelin comes pre-configured to use Hive, Spark, and Cassandra via notebook interface. The "Hadoop Host" has YARN as well as single node HDFS deployed(Hadoop 2.7.4).
 
For more about the package, refer to BigDataLab Wiki.
 
### Q) What version of services are there in Apache Hadoop package?
The table below lists down the information of the various services running as containers in the cluster.
          
| Service Name | Version |
| --- | --- |
| Apache Zeppelin | 0.7 |
| Apache Spark | 2.1 |
| Apache Kafka | 0.10 |
| Cassandra | 3.0 |
| Hive | 2.3.0 |
| Mysql | 5.7 |
| Streamsets | 2.6.0 |
    

### Q) How do I access different services in Apache Hadoop package?
One can access services via Zeppelin notebook or ssh. Zeppelin comes pre-configured to use Hive, Spark, and Cassandra. It provides UI at port 8080. So open your browser and run `http://<services_host_ip>:8080`. Then create a new notebook and start playing around.(view our zeppelin video for more visual understanding)
One can also ssh into a container by running following command:
```sh
sh> ssh root@<services_host_ip> -p <container-ssh-port>
```

**For Example**: one can access Kafka container bash by ssh-ing into container as:
```sh    
sh> ssh root@<services_host_ip> -p 7777
```

##### Note : - Ssh credentials for all containers are same:
               userName: root
               Password: root@123

To know about ssh port of each container, refer Appendix A.2 of BigDataLab Wiki.

### Q) How many hosts do I get in Apache Hadoop package? And what’s the hardware configuration of each host?
One will get a 2 node cluster. One node is known as "Services Host" and the other, termed "Hadoop Host". The "Services Host" has standard Hadoop libraries and packages deployed, each inside a separate docker container. The packages include Hive(2.3.0), Zeppelin(0.7), Kafka(0.10), Streamsets(2.6.0), Spark(2.1), MySQL(5.7) and Cassandra(3.0). The "Hadoop Host" has YARN as well as single node HDFS deployed(Hadoop 2.7.4).

> Services Host has 16 vCPUs, 32 GB memory, and 1TB storage space.

> Hadoop host has 8 vCPUs, 4GB memory, and 1TB storage space.
    
### Q) What is the provisioning time of Apache Hadoop package?
We provide an instant cluster to the user.

### Q) What are the resource options available with BigDataLab Apache Hadoop package?
- Services Host has 16 vCPUs, 32 GB memory, and 1TB storage space.
- Hadoop host has 8 vCPUs, 4GB memory, and 1TB storage space.

### Q) Where are the Sample Applications? How do I run them?
They are located at /home/dceng/BigDataLabs_Sample_Apps/. Each app has README that describes the examples in details. In addition, there are pre-packaged Zeppelin notebooks which can be found on the Zeppelin UI. Also, there are videos demonstrating what are the apps and how to run them.
  
### Q) Why is BigDataLab is built on Docker containers?
For those who are new to containers, it's an operating-system-level virtualization method. Containers have self-contained execution environments-- with their own, isolated CPU, memory, block I/O, and network resources--that share the kernel of the host operating system. Since the kernel of the host operating system is shared, containers are lightweight compared to VMs. Advantage one gets because of this is. Each service as an isolated Linux system on the docker host. Containers make the cluster deployment and management much easy and hassle-free. For more details about docker container, please visit https://docs.docker.com/


### Q) Why using Zeppelin as a notebook interface(and not other notebooks like Jupyter)?
Apache Zeppelin is web-based notebook which allows user to handle data ingestion, data exploration, visualization, shared and collaboration features to Hadoop and Spark from a single user interface. A user can create notebooks and use various interpreters for Python, Spark, Scala, Hive, etc to execute tasks to drive interactive data analytics. For more details about Zeppelin, please visit https://zeppelin.apache.org/
 
### Q) What are resources assigned to yarn managers?
The cluster comes pre-deployed with Hadoop 2.7.4 running on a single node in a pseudo-distributed mode. Hadoop host is pre-configured with ResourceManager(scheduler) having max cores as 2 vCPU cores and max memory as 8192MB. And NodeManager having max cores as 2 vCPU cores and max memory as 4096MB.

For more details about Hadoop setup, refer to Appendix B of BigDataLab wiki.

### Q) What is Streamsets?
The streamsets data collector is an enterprise-grade. Open source, continuous big data ingestion infrastructure. It has an advanced and easy to use User Interface that lets data scientists, developers, and data infrastructure teams easily create data pipelines. Out of the box, Streamsets Data Collector reads from writes to a large number of end-points, including S3, JDBC, Hadoop, Kafka, Cassandra and many others. You can use python, javascript, and java expression language in addition to a large number of pre-built stages to transform and process the data on the fly.

### Q) Are there any additional resources for support?
Following are the support resources: -
* BigDataLab Wiki
* Sample Applications 
* Videos


## Technical FAQ

### Q) What happen when you stop/start a container?
Once a container is stopped, one cannot access the container and service that is running in it. But data stored in the earlier run will persist i.e, one’s data won’t be lost when the container is stopped.

When a user starts a container, one can start using the service running in the container and can access the data stored earlier (before stopping the container).

### Q) Why my spark application is not responding after starting zeppelin or/and another spark applications are running?
Although there can be many reasons for this, if you are getting resource constraints error then you should check spark master UI and stop the unnecessary applications running there.
 
### Q) How do I stop/start spark cluster?
Go to directory 
> /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli/

Run the below command to stop spark cluster.
```sh    
sh> python manage_cluster.py --stop/start <services_host_ip> hl-spark-master
 ```

### Q) How do I stop hive/MySQL/Cassandra/Kafka/zeppelin container?
Go to directory 
> /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli/

Run the below command to stop spark cluster.
```sh    
sh> ssh 10.1.7.51 --stop/start <services_host_ip> <container-name>
```

To know container name of services, refer Appendix A.1 of BigDataLab Wiki.

#### Note: if you stop MySQL container, the hive will not work as it requires MySQL for storing metadata.

### Q) Why I am not able to run hive with MySQL stopped?
Hive requires a database(here we are using MySQL) to store its metadata. So if you stop MySQL, the hive will not be able to access its metadata and will halt or produce an error on run.
 
### Q) How to add Streamsets to the cluster?
Go to directory 
> /opt/bgl/BigDataLab/packages/zeppelin_spark_kafka_cassandra/docker_cli/

Run the below command to add the streamsets container:
```sh
sh> python manage_cluster.py --addon <services_host_ip> streamsets
```
 
### Q) How do I ssh into any container?
One can ssh into the container by running following command:
```sh
    sh> ssh root@<services_host_ip> -p <container-ssh-port>
```

**For Example**: one can access Kafka container bash by ssh-ing into container as:
```sh 
sh> ssh root@<services_host_ip> -p 7777
```
#### Note: Ssh credentials for all containers are same:
           userName: root
           Password: root@123

### Q) Why it takes some time to access the services after every resume of the package?
For every resume, it tries to start all containers and runs all services inside containers. So it takes some time (4 or 5 min) to resume services.