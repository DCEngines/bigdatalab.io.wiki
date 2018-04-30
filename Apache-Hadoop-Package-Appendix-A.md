# Appendix A

## A.1 Container/Service details
The table below lists down the information of the various services running as containers in the
cluster. By referring to the following table you can find out the container name, docker network
IP Address and Version of the service. For example, “Spark-master” service has the container
name “bigdatalaboverlay-spark-master” with container IP “10.0.7.11” and is running Apache Spark 2.1.

|Service Name | Container Name | IP​ ​Address | Version |
| --- | --- | --- | --- |
| Spark-master | bigdatalaboverlay-spark-master | 10.0.7.11 | Spark 2.1 |
| Spark-slave1 | bigdatalaboverlay-spark-slave1 | 10.0.7.3 | Spark 2.1 |
| Spark-slave2 | bigdatalaboverlay-spark-slave2 | 10.0.7.4 | Spark 2.1 |
| Hive | bigdatalaboverlay-hive | 10.0.7.9 | Hive 2.3.0 |
| Mysql | bigdatalaboverlay-mysql | 10.0.7.8 | Mysql 5.7 |
| Kafka | bigdatalaboverlay-kafka-server | 10.0.7.7 | Kafka 0.10 |
| Cassandra | bigdatalaboverlay-cassandra | 10.0.7.5 | Cassandra 3.0 |
| Pig | bigdatalaboverlay-pig | 10.0.7.12 | Pig 0.17 |
| Zeppelin | bigdatalaboverlay-zeppelin | 10.0.7.6 | Zeppelin 0.7 |

## A.2 Pre-Deployed Container port map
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
| Pig SSH | 7790 | 22 |
| Kafka SSH | 7777 | 22 |
| Kafka zookeeper | 2181 | 2181 |
| Kafka broker | 9092 | 9092 |
| Hive SSH | 7778 | 22 |
| Hiveserver web UI | 10002 | 10002 |
| Zeppelin web UI | 8080 | 8080 |
| Zeppelin SSH | 7788 | 22 |
| Cassandra SSH | 7789 | 22 |

## A.3 HDFS and YARN Service Ports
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

## A.4 App Template Ports Details:
The list of ports of App Templates:
### Apache Kafka
| Service Name | Port |
| --- | --- |
| Kafka Broker(not assigned) | 9091 (Initially inactive) |
| Kafka Broker | 9092 |
| Kafka Zookeeper | 2181 |
| Kafka Container SSH | 22 |

## Cassandra
| Service Name | Port |
| --- | --- |
| Internode Communication (not used if TLS enabled) | 7000 (Initially inactive) |
| TLS Internode Communication (used if TLS enabled) | 7001 (Initially inactive) |
| JMX | 7199 (Initially inactive) |
| CQL native transport port | 9042 |
| Thrift client API | 9160 (Initially inactive) |
| Container SSH |22  |

## Mysql 
| Service Name | Port |
| --- | --- |
| MySQL server |3306 |
| X Plugin port | 33060 (Initially inactive) |
| Container SSH | 22 |

## Apache Zeppelin
| Service Name | Port |
| --- | --- |
| Web UI | 8080 |
| Container SSH | 22 |

## Apache Spark
| Service Name | Port |
| --- | --- |
| Spark Web UI | 8080 |
| Spark Master | 7077 |
| Spark Application Monitor | 4040 |
| Container SSH | 22 |

## Apache Hive
| Service Name | Port |
| --- | --- |
| Hive Web UI | 10002 |
| Hive Server | 10000 |
| Container SSH | 22 |

## Streamsets
| Service Name | Port |
| --- | --- |
| Streamsets Web UI | 18630 |
| Container SSH | 22 |
 
## Apache Hadoop
| Service Name | Port |
| --- | --- |
| HDFS NameNode HTTP UI | 50070 |
| HDFS NameNode | 9000 |
| HDFS DataNode HTTP UI | 50075 |
| HDFS SecondaryNameNode | 50090 |
| YARN ResourceManager HTTP UI | 8088 |
| YARN NodeManager HTTP UI | 8042 |
| MapReduce JobHistory HTTP UI | 19888 |
| HDFS DataNode | 50010 |
| HDFS DataNode IPC | 50020 |
| MapReduce JobHistory Server | 10020 |
| YARN ResourceManager Scheduler | 8030 |
| YARN ResourceManager Tracker | 8031 |
| YARN ResourceManager | 8032 |
| YARN ResourceManager Admin | 8033 |
| YARN NodeManager localizer|  8040 |
| Container SSH | 22 |
| Container SSH Alternative Port | 2122 |

## One-Click Machine Learning
| Service Name | Port |
| --- | --- |
| TensorBoard Web UI | 6006 |
| Shiny Server UI | 3838 |
| Jupyter Notebook UI | 8888 |
| Container SSH | 22 |

## Ubuntu
| Service Name | Port |
| --- | --- |
| Container SSH | 22 |
