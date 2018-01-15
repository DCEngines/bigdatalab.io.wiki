# Appendix B
Hadoop node comes pre-configured with necessary HDFS, yarn and map-reduce settings
discussed in the next section.

## B.1 Hadoop Configuration
On Hadoop host, one can find all the Hadoop configuration files at

> $HADOOP_HOME/etc/hadoop​.

#### Note: HADOOP_HOME is set to /usr/local/hadoop/

* **hadoop-env.sh**
  
   Following global variables are pre-configured in hadoop-env.sh (see
/usr/local/hadoop/etc/hadoop/hadoop-env.sh).

   * JAVA_HOME
   * HADOOP_PREFIX
   * HADOOP_HOME
   * HADOOP_CONF_DIR
  
* **Core-site.xml**
  
  Contains information such as the port number used for Hadoop instance( if not
using default ports), memory allocated for the file system, memory limit for storing the
data, and size of Read/Write buffers. Following properties are pre-configured in
core-site.xml (see /usr/local/hadoop/etc/hadoop/core-site.xml on Hadoop node).

  * fs.defaultFS
  * hadoop.proxyuser.root.groups
  * hadoop.proxyuser.root.hosts

* **hdfs-site.xml**

  Contains information such as replication factor, namenode, and datanode paths.
Following are the pre-configured properties set in hdfs-site.xml: (see
/usr/local/hadoop/etc/hadoop/hdfs-site.xml).

  * dfs.replication
  * dfs.webhdfs.enabled
  * dfs.namenode.name.dir
  * dfs.datanode.data.dir

* **mapred-site.xml**
  
  Following are the pre-configured properties in mapred-site.xml: (see
/usr/local/hadoop/etc/hadoop/mapred-site.xml).

  * mapreduce.framework.name
  * mapreduce.jobhistory.address
  * mapreduce.jobhistory.webapp.address

* **yarn-site.xml**

  Following are the pre-configured properties set in yarn-site.xml: (see
/usr/local/hadoop/etc/hadoop/yarn-site.xml):

  * yarn.resourcemanager.hostname
  * yarn.nodemanager.aux-services
  * yarn.application.classpath
  * yarn.nodemanager.delete.debug-delay-sec
  * yarn.nodemanager.resource.memory-mb
  * yarn.nodemanager.resource.cpu-vcores
  * yarn.scheduler.maximum-allocation-vcores

#### Note: - For more information about Hadoop Configuration, visit https://hadoop.apache.org/docs/r2.7.4/index.html
  
## B.2 How to start relevant Hadoop daemons ( viz. HDFS, yarn, and job history
server daemons)

* Start hdfs daemons(includes namenode, datanode & secondarynamenode):

```sh
sh> start-dfs.sh
```
* Start yarn daemons(includes resourcemanager & namenode):

```sh
sh> start-yarn.sh
```

* Stop hdfs daemons:

```sh
sh> stop-dfs.sh
```

* Stop yarn daemons:

```sh
sh> stop-yarn.sh
```
* Start and Stop hdfs daemons individually (namenode /​ ​secondarynamenode /
datanode):

```sh
sh> hadoop-daemons.sh start /​ ​stop <daemon-name​>
```

* Start and Stop Yarn daemons individually (nodemanager / resourceManager):

```sh
sh> yarn-daemons.sh start / stop <daemon-name​>
```

* See java daemons running:
```sh
sh> jps
```

## B.3 Log Files
Logs files are created in directory:

> /usr/local/hadoop/logs

This directory consists of separate log file for each Hadoop daemon and userlogs​ ​directory
consist of logs of an application run by the user on Hadoop.