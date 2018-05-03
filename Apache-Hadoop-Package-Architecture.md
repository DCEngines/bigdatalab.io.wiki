# Architecture
Below is a pictorial representation of the setup. It's a 2 node cluster. Node1 or the **Services host** has standard Hadoop libraries and packages deployed, each inside a separate docker container. The packages include Hive, Zeppelin, Kafka, Pig, Spark, Mysql, and Cassandra. Zeppelin comes preconfigured to use Hive, Spark, and Cassandra via notebook interface. Node1 also acts as Yarn slave. Node 2 or the **Hadoop host** has YARN(both master & slave) as well as single node HDFS. Docker is installed on each node.The **CM-ui** server runs on one of the containers on the ServicesHost. With UI, the user can deploy, manager and administer docker container(s) running on the two hosts. By default, both the hosts are accessible via UI as Endpoints.

![BigDataLab Apache Hadoop Blueprint](https://github.com/DCEngines/BigDataLab/blob/update_wiki_image/bigDataLab_wiki_resource/images/BigDataLab_Apache_Hadoop_Blueprint.png)

Over the cluster, we have an overlay network called **bigdatalaboverlay**, allowing a user to run app template(s) containers in this network on different hosts and these containers can communicate with each other.   
For details on docker overlay network, one can refer to the public documentation at https://docs.docker.com/engine/swarm/networking/

## Pre-deployed Big Data Packages
1. Apache Zeppelin 0.7
2. Apache Spark 2.1
3. Apache Kafka 0.10
4. Cassandra 3.0
5. Apache Hive 2.3.0
6. Mysql 5.7
7. Apache Pig 0.17 

## Big Data App templates
1. Apache Zeppelin 0.7
2. Apache Spark 2.1
3. Apache Kafka 0.10
4. Cassandra 3.0
5. Apache Hive 2.3.0
6. Mysql 5.7
7. Apache Streamsets 2.6.0
8. Apache Hadoop 2.7.4
9. Apache Pig 0.17
10. Apache Hadoop 2.7 (Single node  pseudo mode ) 
11. One-click Machine Learning 
12. Ubuntu 16.04
13. Ubuntu 14.04

## System Details
* Services Host and endpoint host have 16 vCPU, 32 GB memory, and 1TB storage space.
* Hadoop Host has 8 vCPU, 12 GB memory, and 1TB storage space.