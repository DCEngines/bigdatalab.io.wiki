# Cloudera Hadoop Package
## Table Of Contents
* [Overview](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Overview)
* [Architecture](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Architecture)
* [CM-ui](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-Hadoop-CM-ui)
  * [Active Endpoint](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Active-EndPoint)

  **End Point Actions**
  * [Dashboard](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Dashboard)
  * [App Templates](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-App-Templates)
  * [Containers](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Containers)
  * [Container details](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Container-details)
  * [Images](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Images)
  * [Image details](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Image-details)
  * [Networks](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Networks)
  * [Network details](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Network-Details)
  * [Swarm](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Swarm)
  * [Node details](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Node-details)
      
  **SETTINGS**
  * [Endpoints](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-Endpoints)
  * [User Management](https://github.com/DCEngines/bigdatalab.io/wiki/Cloudera-CM-ui-User-Management)
* [Sample Applications](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Sample-Apps)
* [Videos](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Videos)
* [Containers & Ports Details](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Appendix-A)
* [Cloudera Services List](https://github.com/DCEngines/BigDataLab.io/wiki/Cloudera-Hadoop-Package-Appendix-B)

## /etc/hosts Configuration
User's host should have entries in **/etc/hosts** file to work Cloudera's web UI properly :
```sh
<Clouderahost-IP>    sn1.bigdatalaboverlay sn2.bigdatalaboverlay sn3.bigdatalaboverlay
 ```
If the user adds new Cloudera 5.14.x secondary host through CM-ui , then the user has to make the entry in /etc/hosts file for this newly added secondary host container, the format is as below:
```sh
<host ip where container is running>    <container host name>
```

**Note:** Due to resource constraints , it is recommended to start only required services in a BigdataLab cloudera cluster
