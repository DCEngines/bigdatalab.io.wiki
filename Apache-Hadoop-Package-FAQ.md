# FAQ

## General FAQ
### Q) What is BigDataLab?
BigDataLab provides a container based hadoop big data as a service. We provide single click install ability of the most popular hadoop stacks such as Cloudera CDH, hortonworks HDP and plain vanilla apache in a dockerized environment, It comes with an easy to use docker management UI. User can deploy, manage and administer containers without indulging with complex docker CLIs. BigDataLab provides a Run-It-Yourself environment and comes with most standard hadoop libraries and packages, pre-configured. User gets a ready to run dev/test environment for doing ad-hoc big data analysis. User can develop proof-of-concepts or simply start learning and experimenting with hadoop.

Refer to BigDataLab wiki for more information.

### Q) What all I get if I purchase Apache Hadoop package?
Apache hadoop package comes with a 2 node setup. Node1 or the "services host" has standard hadoop libraries and packages deployed, each inside separate docker containers. The packages include Hive, Zeppelin, Kafka, Pig, Spark, Mysql and Cassandra. Zeppelin comes preconfigured to use Hive, Spark and cassandra via notebook interface. Node1 also act as Yarn slave for Hadoop setup. Node 2 or the "Hadoop host" has YARN (master & slave) as well as single node HDFS deployed. Docker is installed on each node. The container management UI runs in a dedicated container on Node1. By default, both the hosts (ie services host and hadoop host) show up as Endpoints on the container management UI.
 
For more about the package, refer to BigDataLab Wiki.

### Q) What is Container Management UI and its features? 
CM-ui is an easy to use docker container management UI. The web UI allows user to deploy, manage and administer  Docker containers, container images, and overlay networks.

### Q) Which services come pre-configured with the Apache Hadoop package?
          
| Service Name | Version |
| --- | --- |
| Apache Zeppelin | 0.7 |
| Apache Spark | 2.1 |
| Apache Kafka | 0.10 |
| Cassandra | 3.0 |
| Hive | 2.3.0 |
| Mysql | 5.7 |
| Pig | 0.17 |
    

### Q) How do I access different services in Apache Hadoop package?
One can access services via Zeppelin notebook or ssh. Zeppelin comes pre-configured to use Hive, Spark, and Cassandra. It provides UI at port 8080. So open your browser and run `http://<services_host_ip>:8080`. Then create a new notebook and start playing around.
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

### Q) How many hosts does one get with Apache Hadoop package? And what’s the hardware configuration of each host?
One gets a 2 node setup. First node is known as "Services Host" and the other, "Hadoop Host". The "Services Host" has standard hadoop libraries and packages deployed, each inside a separate docker container. The packages include Hive(2.3.0), Zeppelin(0.7), Kafka(0.10), Pig(0.17), Spark(2.1), mysql(5.7) and cassandra(3.0). The "Hadoop Host" has YARN as well as single node HDFS deployed(hadoop 2.7.5).

>    Services Host has 16 vCPUs, 32 GB memory and 1TB storage space.

>    Hadoop host has 8 vCPUs, 12GB memory and 1TB storage space.
    
### Q) What is the provisioning time of Apache Hadoop package?
Zero time. The cluster comes pre-deployed, pre-configured. 

### Q) What are the resource options available with BigDataLab Apache Hadoop package?
- Services Host has 16 vCPUs, 32 GB memory, and 1TB storage space.
- Hadoop host has 8 vCPUs, 12GB memory, and 1TB storage space.

### Q) Where are the Sample Applications? How do I run them?
On Services Host at `/home/dceng/bigdatalab.io/bigdatalab_sample_apps/`. Each app has README that describes the examples in details. In addition, there are pre-packaged Zeppelin notebooks which can be found on the Zeppelin UI.
  
### Q) Why is BigDataLab is built on Docker containers?
For those who are new to containers, it's an operating-system-level virtualization method. Containers have self-contained execution environments-- with their own, isolated CPU, memory, block I/O, and network resources--that share the kernel of the host operating system. Since the kernel of the host operating system is shared, containers are lightweight compared to virtual machines. Each service runs as an isolated Linux system on the docker host. Containers make the cluster deployment and management much easy and hassle-free. For more details about docker container, please visit https://docs.docker.com/


### Q) Why using Zeppelin as a notebook interface(and not other notebooks like Jupyter)?
Apache Zeppelin is web-based notebook which allows user to handle data ingestion, data exploration, visualization, shared and collaboration features to Hadoop and Spark from a single user interface. A user can create notebooks and use various interpreters for Python, Spark, Scala, Hive, etc to execute tasks to drive interactive data analytics. For more details about Zeppelin, please visit https://zeppelin.apache.org/
 
### Q) What are resources assigned to yarn managers?
The cluster comes pre-deployed with Hadoop 2.7.5 running on a single node in a pseudo-distributed mode. Hadoop host is pre-configured with ResourceManager(scheduler) having max cores as 2 vCPU cores and max memory as 8192MB. And NodeManager having max cores as 2 vCPU cores and max memory as 4096MB.

### Q) Are there any additional resources for support?
Following are the support resources: -
* BigDataLab Wiki
* Sample Applications 
* Videos

### Q) How to resolve frequent disconnectivity of VPN?
There can various reason for disconnectivity of VPN. Some of them are:
1. If you are getting below message in the Openvpn logs
 
   `"openvpn [SV4ServerCert] Inactivity timeout (--ping-restart), restarting"`
   
   That means network bandwidth is low so it is getting disconnected after the inactive timeout. For this issue,    increase the Keepalive parameters in the Openvpn client file(.ovpn file). Add below line in the Openvpn client file  

   > keepalive 60 600

2. Running two Openvpn clients on the same machine. make sure the that you been connected with only one VPN.

## Technical FAQ

### Q) What happen when you stop/start a container?
Once a container is stopped, one cannot access the container and service that was running inside it. But data stored in the earlier run will persist i.e, data won’t be lost when the container is stopped.

### Q) Why my spark application is not responding after starting zeppelin or/and another spark applications are running?
If you are getting `resource constraints error` then you should check spark master UI and stop the unnecessary applications running there.
 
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

### Q) Why it takes some time to access the services after the endpoints are restarted?
After every restart, the system tries to start all containers and services inside containers. So it may take some time (4 or 5 min) to resume the services.