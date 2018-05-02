# Appendix A

## A.1 Container/Service details

The table lists the information of the various services running in containers in the cluster. By referring to the following table one can find out the service name, docker container name and container’s ip address. For example, **HBase Master** service is running in container **sn1** with IP address **10.0.7.147**. 

| Service Name | Container Name | IP Address |
| --- | --- | --- |
| CM Service Alert Publisher | cm | 10.0.7.146 |
| CM Service Event Server | cm | 10.0.7.146 |
| CM Service Host Monitor | cm | 10.0.7.146 |
| CM Service Monitor | cm | 10.0.7.146 |
| HBase Thrift Server | sn1 | 10.0.7.147 |
| HBase Master | sn1 | 10.0.7.147 |
| HBase RegionServer | sn1 | 10.0.7.147 |
| HDFS DataNode | sn1 | 10.0.7.147 |
| HDFS NameNode | sn1 | 10.0.7.147 |
| Hive Metastore Server | sn1 | 10.0.7.147 |
| HIveserver2 | sn1 | 10.0.7.147 |
| Hive WebHCat Server | sn1 | 10.0.7.147 |
| Hue Server | sn1 | 10.0.7.147 |
| Oozie Server | sn1 | 10.0.7.147 |
| Spark(Standalone) Master | sn1 | 10.0.7.147 |
| Spark(Standalone) Worker | sn1 | 10.0.7.147 |
| YARN (MR2 included) JobHistory Server | sn1 | 10.0.7.147 |
| YARN(MR2 included) NodeManager | sn1 | 10.0.7.147 |
| YARN(MR2 included) ResourceManager | sn1 | 10.0.7.147 |
| ZooKeeper Server | sn1 | 10.0.7.147 |
| HBase RegionServer | sn2 | 10.0.7.148 |
| HDFS DataNode | sn2 | 10.0.7.148 |
| HDFS SecondaryNameNode | sn2 | 10.0.7.148 |
| YARN(MR2 included) NodeManager | sn2 |10.0.7.148 |
| Zookeeper Server | sn2 | 10.0.7.148 |
| HBase RegionServer | sn3 | 10.0.7.149 |
| HDFS DataNode | sn3 | 10.0.7.149 |
| Spark(Standalone) Worker | sn3 | 10.0.7.149 |
| YARN(MR2 included) NodeManager | sn3 | 10.0.7.149 |
| ZooKeeper Server | sn3 | 10.0.7.149 |

## A.2 Container port map
The table lists down the service name and its port mapping. The “Host Port” column has the port on which container’s port has been mapped.

| Service Name | Host Port | Container Port |
| --- | --- | --- |
| SSH | 15000 | 22(cm) | 
| CM Web UI | 32797 | 7180 |
| SSH | 15001 | 22(sn1) |
| ResourceManager Application Web UI| 33007 | 8088 |
| Oozie Web console | 33004 | 8888
| HiveServer2 Web UI | 33003 | 10002 |
| Oozie Web Console | 33005 | 11000 |
| Spark Master Web UI | 33006 | 18080 |
| Yarn Jobhistory Web UI | 33008 | 19888 |
|  HDFS Web UI | 33002 | 50070 |
| HBase Master Web UI | 33001 | 60010 |
| SSH | 15002 | 22(sn2) |
| SSH | 15003 |  22(sn3) |