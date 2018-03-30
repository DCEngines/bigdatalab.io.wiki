# Apache Hadoop Package Services
The cluster comes pre-configured with 7 Hadoop services. The services are all deployed on
Node1 or the "Services host". This section talks about each individual Hadoop service, how to
access the service and corresponding container.

## Zeppelin (v0.7.3)
Apache Zeppelin is a web-based notebook which allows a user to handle data ingestion, data
exploration, visualization, sharing and collaboration features to Hadoop and Spark from a single
user interface. A user can create notebooks and use various interpreters for python, spark etc. to
execute tasks to drive interactive data analytics. Zeppelin’s interpreter comes pre-configured for
Hive, Spark, and Cassandra. One can find interpreter configurations by clicking on the
interpreter option on zeppelin home page.

![BigDataLab Apache Hadoop Zeppelin](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Apache_Hadoop_Zeppelin.png)

* **IP**:​ `​10.0.7.6`
* **Zeppelin​ ​UI**​: `http://<services_host_ip>:8080`
* **How to​ ​SSH**​: 
```sh 
sh> ssh root@<services_host_ip> -p 7788
```
* **Credentials​**:
  * userName: root
  * Password: root@123

## Apache Spark (v2.1)
Apache Spark is a fast and general engine for big data processing, with built-in modules for
streaming, SQL, machine learning and graph processing. The Spark cluster consists of three
nodes comprising of master and 2 workers. Every Spark worker container is allocated 8GB of
RAM and 2 vCPUs.

* **IP**: `​10.0.7.11,​ ​10.0.7.3,​ ​10.0.7.4`
* **Spark​ ​UI**​: `http://<services_host_ip>:8888`
* **SSH​ ​to​ ​spark​ ​master​ ​node​**: 
```sh 
sh> ssh root@<services_host_ip> -p 7770 
```
* **Credentials​**:
  * userName: root
  * Password: root@123

Since Zeppelin comes pre-configured to use the spark, one can instantly create spark notebooks
and run spark code. Spark jobs can also be submitted over Linux shell. Refer to port map table
in Appendix A for ssh port map for spark master and slaves.

## Apache Kafka (v0.10)
Apache Kafka is an open-source stream processing platform. It provides a unified,
high-throughput, low-latency platform for handling real-time data feeds. using scalable pub/sub
message queue. Kafka, by default, doesn't come pre-connected to any service. By following
standard procedure, one can use Kafka with streamsets, spark or run Kafka producer and
consumers on a shell. It’s pre-configured such that it can be accessed from any container as well
as from remote host.

One can access Kafka-server’s bash by ssh-ing into the container.

* **IP**:​ ​`10.0.7.7`
* **How to​ ​SSH**​: 
```sh 
sh> ssh root@<services_host_ip> -p 7777
```
* **Credentials​**:
  * userName: root
  * Password: root@123

## Cassandra (v3.0)
Apache Cassandra is an open-source distributed NoSQL database management system. Zeppelin is pre-configured with Cassandra. One can directly write cqlsh codes using Cassandra interpreter in zeppelin notebooks.

* **IP**:​ ​`10.0.7.5`
* **How to​ ​SSH**​: 
```sh 
sh> ssh root@<services_host_ip> -p 7789
```
* **Credentials​**:
  * userName: root
  * Password: root@123

## Apache Hive (v2.3.0)
Apache Hive is a data warehouse software project built on top of Apache Hadoop for providing
data summarization, query, and analysis. Zeppelin comes pre-configured with hive interpreter.
You can directly run hive queries using hive interpreter in Zeppelin.

* **IP**:​ ​`10.0.7.9`
* **How to​ ​SSH**​: 
```sh 
sh> ssh root@<services_host_ip> -p 7778
```
* **Credentials​**:
  * userName: root
  * Password: root@123

## Apache Streamsets (v2.6.0)
The streamsets data collector is an enterprise-grade, open source, continuous big data ingestion
infrastructure. It has an advanced and easy to use User Interface that lets data scientists,
developers, and data infrastructure teams easily create data pipelines. Out of the box,
StreamSets Data Collector reads from and writes to a large number of end-points, including S3,
JDBC, Hadoop, Kafka, Cassandra and many others. You can use Python, Javascript, and Java
Expression Language in addition to a large number of pre-built stages to transform and process
the data on the fly.

By default, Streamsets container is not in RUNNING state. One can manually start it using
container start CLI.

* **IP**:​ ​`10.0.7.10`
* **How to​ ​SSH**​: 
```sh 
sh> ssh root@<services_host_ip> -p 7779
```
* **Credentials​**:
  * userName: root
  * Password: root@123
* **How​ ​to​ ​start​ ​Streamsets​ ​container**:
```sh
sh> python manage_cluster.py --add <services_host_ip> streamsets
```
