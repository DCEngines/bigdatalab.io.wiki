# CM-ui App Templates
The App Templates section show a list of pre-configured packages that can be deployed as ready to run containers with a single click. You can leave all the settings to default. When the container is launched you’ll see it running in the ‘Containers’ tab in the CM-ui UI

![BigDataLab Apache CM-ui App Templates](https://github.com/DCEngines/BigDataLab/blob/update_wiki_image/bigDataLab_wiki_resource/images/BigDataLab_Apache_Portainer_App_Templates.png)

## Zeppelin (v0.7.3)
Apache Zeppelin is a web-based notebook which allows a user to handle data ingestion, data exploration, visualization, sharing and collaboration features to Hadoop and Spark from a single user interface.The user can create notebooks and use various interpreters for python, spark etc. to execute tasks to drive interactive data analytics.

* **Configuration:** 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* **Zeppelin UI:** 
  ```url
  http://<host_ip>:<mapped_port>
  ```
  * host_ip:  It is the host IP where Zeppelin container is created.
  * mapped_port: It is the host port that is mapped to Zeppelin container’s 8080 port.

* **Howto SSH:** 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip: It is host IP where Zeppelin container is created.
  * mapped_port: It is the host port that is mapped to Zeppelin container’s 22 port. 

* **SSH Credentials:**
  * userName: root
  * Password: root@r123
 
## Apache Spark (v2.1)
Apache Spark is a fast and general engine for big data processing, with built-in modules for streaming, SQL, machine learning and graph processing. The Spark App templates consist of master app template and slave app template. So one can create n nodes Spark cluster using these app templates. A user should create the slave container(s) first and then pass the IP address(es) of these slave container(s) to master on creation. Every Spark worker container is allocated 8GB of RAM and 2 vCPUs.

* **Spark Slave Configuration:** 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.
 
* **Spark Master Configuration:**

  Apart from above configuration, one additional parameter is required in Spark Master app template that is Slave IPs. It is a comma(,) separated list of Spark slave container IP(s) to create Spark Cluster.

  * Spark UI: 
  ```sh
  http://<host_ip>:<mapped_port>
  ```
    * host_ip:  It is the host IP where Spark master container is created.
    * mapped_port: It is the host port that is mapped to Spark master container’s 8080.
    
  * SSH to spark master node: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
    * host_ip:  It is the host IP where Spark master container is created.
    * mapped_port: It is the host port that is mapped to Spark master container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123

## Apache Kafka (v0.10)
Apache Kafka is an open-source stream processing platform. It provides a unified, high-throughput, low-latency platform for handling real-time data feeds. using scalable pub/sub message queue. By following standard procedure, one can use Kafka with Streamsets, Spark or run Kafka producer and consumers on a shell. It’s pre-configured such that it can be accessed from any container on the same network.

One can access Kafka-server’s bash by ssh-ing into the container.

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* Howto SSH:
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip: It is the host IP where Kafka container is created.
  * mapped_port: It is the host port that is mapped to Kafka container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123

## Cassandra (v3.0)
Apache Cassandra is an open-source distributed NoSQL database management system.
One can access Cassandra’s bash by ssh-ing into the container.

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* Howto SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where Cassandra container is created.
  * mapped_port: It is the host port that is mapped to Cassandra container’s 22 port.

* SSH Credentials:
  * userName:root
  * Password: root@123

## Apache Hive (v2.3.0)
Apache Hive is a data warehouse software project built on top of Apache Hadoop for providing data summarization, query, and analysis. 
One can access Hive’s bash by ssh-ing into the container.

* Configuration: 
  * Name: Name of the container.
  * IP address of Hadoop Namenode: IP address of Hadoop Namenode host or container. 
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* Hive Web UI:  
  ```sh
  http://<host_ip>:<mapped_port>
  ```
  * host_ip: It is the host IP where Hive container is created.
  * mapped_port: It is the host port that is mapped to Hive container’s 10002.
    
* Howto SSH: 
  ```sh  
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip: It is the host IP where Hive container is created.
  * mapped_port: It is the host port that is mapped to Hive container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123
 
## Apache Pig (v0.17)
Apache Pig is a high-level platform for creating programs that run on Apache Hadoop. The language for this platform is called Pig Latin. Pig can execute its Hadoop jobs in MapReduce. Pig Latin abstracts the programming from the Java MapReduce idiom into a notation which makes MapReduce programming high level, similar to that of SQL for relational database management systems.
One can access Pig’s bash by ssh-ing into the container.

* Configuration: 
  * Name: Name of the container.
  * IP address of Hadoop Namenode: IP address of Hadoop Namenode host or container. 
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* Howto SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip: It is the host IP where Pig container is created.
  * mapped_port: It is the host port that is mapped to Pig container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123 
 
## Apache Streamsets (v2.6.0)
The StreamSets data collector is an enterprise-grade, open source, continuous big data ingestion infrastructure. It has an advanced and easy to use User Interface that lets data scientists, developers, and data infrastructure teams easily create data pipelines. Out of the box, StreamSets Data Collector reads from and writes to a large number of end-points, including S3, JDBC, Hadoop, Kafka, Cassandra and many others. You can use Python, Javascript, and Java Expression Language in addition to a large number of pre-built stages to transform and process the data on the fly. 

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* How to SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where Streamsets container is created.
  * mapped_port: It is the host port that is mapped to Streamsets container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123

## Mysql (v5.7)
MySQL is a relational database management system (RDBMS) based on Structured Query Language (SQL), the most popular language for adding, accessing, and processing data in a database.

* Configuration: 
  * Name: Name of the container.
  * MYSQL_ROOT_PASSWORD: Password of the Mysql root user.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* How to SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where Mysql container is created.
  * mapped_port: It is the host port that is mapped to Mysql container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123
 
## Apache Hadoop (v2.7.4)
Apache Hadoop is deployed in pseudo-distributed mode i.e, it deploys as single container Hadoop consists a Datanode, Namenode, Secondarynamenode, Resourcemanager, Nodemanager, and Jobhistoryserver. For details about Hadoop, visit http://hadoop.apache.org/.
 
* Configuration: 
  * Name: Name of the container.
   * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* Hadoop Resources:
  * ResourceManager(scheduler) : - 
    
    Max Core Allocation: 2 vCPU Cores
    
    Max Mem Allocation: 8192 MB
    
  * NodeManager : -
    
    Max Core Allocation: 2 vCPU Cores
    
    Max Mem Allocation: 4096 MB

 
## One-Click Machine Learning
The One-Click Machine Learning app template supports all the popular machine learning frameworks allowing you to define models and then train them. 
* Build on Ubuntu:16.04, this app template comes pre-configured with:
  * Python Virtualenv
  * R Programming Language
  * NumPy
  * Pandas
  * Matplotlib
  * Nose
  * SymPy
  * Scikit-learn
  * TensorFlow
  * Keras
  * PyTorch with python 3.5/2.7 CUDA 8
  * Torchvision
  * SpaCy
  * Gensim
  * R Shiny
  * Jupyter Notebook
  * Theano
  * H5py

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network.

* How to open Jupyter notebook:
  * Go inside the container & run the below command: 
   ```sh 
   jupyter notebook list 
   ```
  * Copy the token given as output & open browser and type,   
   ```sh
   http://<host address>:<mapped port for 8888>/token=<token taken from above step>
   ````
* How to SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where One-Click Machine Learning container is created.
  * mapped_port: It is the host port that is mapped to One-Click Machine Learning container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123


## Ubuntu 16.04 & 14.04
Ubuntu is an open source operating system for computers. It is a Linux distribution based on the Debian architecture. BigDatalab provides bare metal lightweight ubuntu with SSH configured.

* Configuration: 
  * Name: Name of the container.
  * Port mapping:  User can specify a specific host port mapping for a specific container port, else the container port will be mapped to a random host port.
  * Network: Name of the network. 

* How to SSH: 
  ```sh
  sh> ssh root@<host_ip> -p <mapped_port>
  ```
  * host_ip:  It is the host IP where Ubuntu container is created.
  * mapped_port: It is the host port that is mapped to Ubuntu container’s 22 port.

* SSH Credentials:
  * userName: root
  * Password: root@123