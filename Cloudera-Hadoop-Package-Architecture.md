# Architecture
Cloudera package comes with 4 nodes ( every node is a docker container ) Cloudera cluster running on a single host. It runs on a docker bridge network. There are all services(which comes with Cloudera manager 5.8) like Hive, HDFS, Yarn, Spark etc are up and running. Node-1 is the primary node and Cloudera manager is running here alongside other services while other nodes are secondary nodes where other big data tools are deployed.

![BigDataLab Cloudera Blueprint](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Cloudera_Blueprint.png)
