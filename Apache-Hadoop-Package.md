# Apache Hadoop Package
## Table Of Contents
* [Overview](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Overview)
* [Architecture](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Architecture)
* [Pre-Deployed Services](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-Pre-Deployed-Services)
* [CM-ui](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-Hadoop-CM-ui)
  * [Active Endpoint](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Active-EndPoint)
  
  **End Point Actions**
  * [Dashboard](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Dashboard)
  * [App Templates](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-App-Templates)
  * [Containers](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Containers)
  * [Container details](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Container-details)
  * [Images](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Images)
  * [Image details](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Image-details)
  * [Networks](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Networks)
  * [Network details](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Network-Details)
  * [Swarm](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Swarm)
  * [Node details](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Node-details)
  
  **SETTINGS**
  * [Endpoints](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-Endpoints)
  * [User Management](https://github.com/DCEngines/bigdatalab.io/wiki/Apache-CM-ui-User-Management)
* [Sample Applications](https://github.com/DCEngines/BigDataLab.io/wiki/Sample-Applications)
* [Videos](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Videos)
* [Containers & Ports Details](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Appendix-A)
* [Hadoop Host Details](https://github.com/DCEngines/BigDataLab.io/wiki/Apache-Hadoop-Package-Appendix-B)



## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Apache web UI properly :
```sh
<Endpoint_IP>  bigdatalaboverlay-mysql  bigdatalaboverlay-pig   bigdatalaboverlay-hive  bigdatalaboverlay-kafka-server bigdatalaboverlay-zeppelin  bigdatalaboverlay-cassandra   bigdatalaboverlay-spark-master bigdatalaboverlay-spark-slave2  bigdatalaboverlay-spark-slave1 
 ```
If the user adds new container through CM-ui , then the user has to make the entry in /etc/hosts file for this newly added container, the format is as below:
```sh
<host_ip_where_container_is_running>    <container_host_name>
```
