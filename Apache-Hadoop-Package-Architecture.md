# Architecture
Below is a pictorial representation of the Hadoop setup user gets access to. It's a 2 node cluster.
Node1 or the "services host" has specific Hadoop libraries and packages deployed, each inside
a separate docker container (section 4 discusses these packages in detail). The packages
include Hive, Zeppelin, Kafka, Streamsets, Spark, Mysql, and Cassandra. Zeppelin comes
pre-configured to use Hive, Spark, and Cassandra via notebook interface. Node 2 or the
"Hadoop host" has YARN as well as single node HDFS deployment.

![BigDataLab Apache Hadoop Blueprint](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Apache_Hadoop_Blueprint.png)

## Hadoop Packages
1. Apache Zeppelin 0.7
2. Apache Spark 2.1
3. Apache Kafka 0.10
4. Cassandra 3.0
5. Hive 2.3.0
6. Mysql 5.7
7. Streamsets 2.6.0

## System Details
Each cluster node has 16 vCPU, 32 GB memory, and 1TB storage space.
