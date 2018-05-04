# Architecture
Cloudera package comes with 4 nodes ( every node is a docker container ) Cloudera cluster running on a single host. It runs on a docker default bigdatalaboverlay network. Node-1 has the cloudera manager,cloudera deamons,cloudera agents & postgres db installed.And Other three nodes have a HDFS,NameNode,SecondaryNameNode,Hive,HBase,Hue,Spark and OOzie services installed.

![BigDataLab Cloudera Blueprint](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Cloudera_Blueprint.png)
