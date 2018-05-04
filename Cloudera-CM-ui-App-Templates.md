# CM-UI App Templates

This section provides Cloudera 5.14.x Installation option , Cloudera 5.14 Host template and bare-metal Ubuntu 16.04 template:

![Cloudera Cm-ui App Templates](https://github.com/DCEngines/BigDataLab/blob/master/bigDataLab_wiki_resource/images/BigDataLab_Cloudera_App_Templates.png)

### Install Cloudera CDH 5.14
Initially, a user will use the **Install Cloudera CDH 5.14** option and install 4 node Cloudera cluster with one CM container and 3 secondary containers. It will take approx. 20min. During installation, It instantiates all containers, installs all Cloudera daemons and starts them, downloads all parcels like Spark, Hue, HDFS, etc and create the cluster. After installation, User can access CM UI.
It has a four step installation which includes container creation,installing cloudera,downloading parcels and creating the BigDataLab cluster,user can see the status of each installation step on UI.

The user will get following Big Data Services after installation:
* HDFS
* HBase
* Yarn
* Hive
* Hue
* Oozie
* Spark
* Zookeeper

Apart from above, User can add more secondary container to its Cloudera cluster by starting the "Cloudera 5.14 Host" app template(take 3 min. to start) and add it to the cluster using CM UI.
