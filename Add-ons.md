# Add-ons 
Cloudera Manager docker cluster comes predeployed with Apache Spark 1.6. In case one wants to try spark structured streaming (Apache spark 2.1) with Kafka, Cassandra and Zeppelin, these services can be deployed additionally by following steps prescribed in Appendix A. Following are the additional packages one can deploy.

* Apache Spark v2.1 cluster
* Apache Kafka v0.10
* Cassandra v3.0
* Zeppelin v0.7.3

## Apache Spark v2.1 Cluster
Apache Spark is a fast and general engine for big data processing, with built-in modules for
streaming, SQL, machine learning and graph processing. The Spark cluster consists of three
nodes comprising of master and 2 slaves in standalone mode. It is running in standalone cluster mode.

* **Spark​ ​master UI**​: `http://<cloudera_host_ip>:8888`
* **SSH​ ​to​ ​spark​ ​master​ ​node​**:
```sh
sh> ssh root@<cloudera_host_ip> -p 7770
```
* **Credentials**​:
  * userName: root
  * Password: root@123

#### Note: - To deploy Apache Spark cluster, go to Appendix A.5

## Apache Kafka v0.10
Apache Kafka is an open-source stream processing platform. It provides a unified, high-throughput, low-latency platform for handling real-time data feeds. using scalable pub/sub message queue.Kafka, by default, doesn't come pre-connected to any service. By following standard procedure, one can use Kafka with a Spark or run Kafka producer and consumers on a shell. It’s pre-configured such that it can be accessed from any container as well as from remote host.

One can access Kafka-server’s bash by ssh-ing into the container.

* **How to SSH​**:
```sh
sh> ssh root@<cloudera_host_ip> -p 7777
```
* **Credentials**​:
  * userName: root
  * Password: root@123

#### Note: - To deploy Apache Kafka container, go to Appendix A.4

## Cassandra v3.0
Apache Cassandra is an open-source distributed NoSQL database management system.
One can access Cassandra’s bash by ssh-ing into the container.

* **How to SSH​**:
```sh
sh> ssh root@<cloudera_host_ip> -p 7789
```
* **Credentials**​:
  * userName: root
  * Password: root@123

#### Note: - To deploy Cassandra container, go to Appendix A.2

## Zeppelin v0.7.3
Apache Zeppelin is a web-based notebook which allows a user to handle data ingestion, data
exploration, visualization, sharing and collaboration features to Hadoop and Spark from a single
user interface. The user can create notebooks and use various interpreters for python, spark etc. to execute tasks to drive interactive data analytics. One can find interpreter configurations by clicking on the interpreter option on zeppelin home page.

* **Zeppelin​ ​UI**​: `http://<cloudera_host_ip>:8080`
* **How to SSH​**:
```sh
sh> ssh root@<cloudera_host_ip> -p 7788
```
* **Credentials**​:
  * userName: root
  * Password: root@123

#### Note: - To deploy Zeppelin container, go to Appendix A.3

#### Note: These tools are not compatible with your Cloudera cluster which means Cloudera manager does not manage these tools. E.g Cloudera Kafka is built over Scala 2.10 and hence it may not be compatible with apache spark 2.1 unless you find right dependencies.
