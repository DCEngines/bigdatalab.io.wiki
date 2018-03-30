# Appendix A

## A.1 Container/Service details
The table below lists down the information of the various services running as containers in the
cluster. By referring to the following table you can find out the container name, docker network
IP Address and Version of the service. For example, “Spark-master” service has the container
name “hl-spark-master” with container IP “10.0.7.2” and is running Apache Spark 2.1.

|Service Name | Container Name | IP​ ​Address | Version |
| --- | --- | --- | --- |
| Spark-master | hl-spark-master | 10.0.7.11 | Spark 2.1 |
| Spark-slave1 | hl-spark-slave1 | 10.0.7.3 | Spark 2.1 |
| Spark-slave2 | hl-spark-slave2 | 10.0.7.4 | Spark 2.1 |
| Hive | hl-hive | 10.0.7.9 | Hive 2.3.0 |
| Mysql | hl-mysql | 10.0.7.8 | Mysql 5.7 |
| Kafka | hl-kafka-server | 10.0.7.7 | Kafka 0.10 |
| Cassandra | hl-cassandra | 10.0.7.5 | Cassandra 3.0 |
| Streamsets | hl-streamsets-dc | 10.0.7.10 | Streamsets 2.6.0 |
| Zeppelin | hl-zeppelin | 10.0.7.6 | Zeppelin 0.7 |

## A.2 Container port map
The table below lists down the service name and its port mapping. The “Host Port” column has
the port on which container’s port has been mapped. For example, Spark master web UI, it is
running by default on container’s 8080 port and it has been mapped to Host’s 8888 port. Hence
you can go to the browser and access `<host-ip>:8888` and you will be able to access spark
master web UI which is running on container’s 8080 port.

| Service​ ​name | Host​ ​Port | Container​ ​Port |
| --- | --- | --- |
| Spark Master web UI | 8888 | 8080 |
| Spark Application Monitor | 4040 | 4040 |
| Spark Master | 7077 | 7077 |
| Spark Master SSH | 7770 | 22 |
| Spark Slave 1 SSH | 7771 | 22 |
| Spark Slave 2 SSH | 7772 | 22 |
| Streamsets-dc web UI | 18630 | 18630 |
| Streamsets SSH | 7779 | 22 |
| Kafka SSH | 7777 | 22 |
| Kafka zookeeper | 2181 | 2181 |
| Kafka broker | 9092 | 9092 |
| Hive SSH | 7778 | 22 |
| Hiveserver web UI | 10002 | 10002 |
| Zeppelin web UI | 8080 | 8080 |
| Zeppelin SSH | 7788 | 22 |
| Cassandra SSH | 7789 | 22 |

## HDFS and YARN Service Ports
This table consists of main ports(not all) that can be used for accessing Hadoop service or view
hadoop cluster on UI.

| Hadoop​ ​Service | Ports | Description |
| --- | --- | --- |
| NameNode WebUI | 50070 | Web UI to look at current status of HDFS, explore the file system |
| NameNode metadata service | 9000 | File system metadata operations |
| DataNode | 50075 | DataNode WebUI to access the status, logs etc. |
| Secondary NameNode | 50090 | Checkpoint for NameNode metadata |
| Resource Manager WebUI | 8088 | Web UI for Resource Manager |
| Node Manager WebUI | 8042 | Web UI for Node Manager |
| Job History Service | 19888 | Web UI for Job History Service |
