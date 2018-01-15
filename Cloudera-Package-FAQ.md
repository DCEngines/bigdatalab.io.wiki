# FAQ

### Q) What is Cloudera package that BigDataLab is providing?
Cloudera Package is a single-host, multi-node containers deployment of CDH 5.8 and Cloudera Manager 5.8. It provides a 4 node ( every node is a docker container) Cloudera cluster with a container which is named as a primary node which has Cloudera Manager and other containers, named as secondary nodes, which Cloudera manager manages.

One can also start additional services as separate containers apart from the services provided by Cloudera. To know more, check out the BigDataLab Wiki.

### Q) How to access cloudera container terminal?
Run the below command on Cloudera Manager Host:
```sh
sh> docker ps (to get container names)

sh> docker exec -it <container-name> bash
```

### Q) What version of Cloudera Manager is deployed? What are the versions of services in CM package?
Please refer to Appendix B.1 of Cloudera Hadoop Package section of BigDataLab Wiki.

### Q) Kafka is not working after downloading parcels and adding service to the cluster. Where did I go wrong?
Make sure you set Java Heap Size of Kafka Broker correctly. Initially, Cloudera sets it to be 50 MiB change it to 256 MiB and restart Kafka service.
 
### Q) Why I am getting “java.lang.ClassNotFoundException:$iwC$” error in spark-shell?
Spark applications normally send their compiled code as jar files to the executors. This way the function that you map is present on the executors. The situation is more tricky in spark-shell. It has to compile and broadcast the code for your every line interactively. There is not even a class you're operating inside. It creates these fake $$iwC$$ classes to solve this. Normally this works out well, but you may have hit a spark-shell bug.

You can try to work around it by putting your code inside a class in spark-shell:

Change this 
 > val result = rdd.map(x => 1)

to this 
> object Obj { val mapper = { x: String => 1 } } val result = rdd.map(Obj.mapper)

But it is probably safest to implement your code as an application instead of just writing it in spark-shell.

Reference - https://stackoverflow.com/questions/34218114/why-the-map-function-of-sc-cassandratabletest-users-selectusername-ca

### Q) How do I do port mapping of a container at runtime? How to access container ports which aren’t mapped?
Suppose you want to access Yarn web UI which is running on container’s port 8088 at Physical-host-IP:Port(say 8118).
You can do that using IP-tables
```sh
sh> iptables -t nat -A  DOCKER -p tcp --dport <host-port> -j DNAT --to-destination <container-ip>:<container-port>
```

You can find the container’s IP where yarn is being hosted via CM UI.

### Q) How to resolve resource crunch errors?
Go to the Resources page on each host to see how much resource each service is using. You can lower the number of resources used by each service by going to the configuration tab and changing it.

Ideally, you should only run the services you require. This would avoid resource crunch problems.

### Q) What all I get If I purchase Cloudera Package?
Cloudera package comes with 4 nodes ( every node is a docker container ) Cloudera cluster running on a single host. It runs on a docker bridge network. There are services like Hive, HDFS, Yarn, Spark which come preconfigured in individual containers. Node-1 is the primary node and Cloudera manager is running here alongside other services while other nodes are secondary nodes where other big data tools are deployed.

One can also start additional services such as Apache Kafka (v0.10), Apache Spark (v2.1), Cassandra (v3.0) and Zeppelin (v0.7.3) as separate container apart from the services provided by Cloudera.

For more information, read BigDataLab Wiki.

### Q) Where can I access different services in Cloudera package?
One can see all Cloudera services(not additional services) on Cloudera manager UI. And can access a service by going to the specific Cloudera container where that service is running.
To enter a docker container, use below command:
```sh
sh> docker exec -it <container-name> bash
```
#### Note: run the above command on Cloudera host.
    
### Q) How to start additional services apart from Cloudera services?
To start the additional services, please read Appendix A of Cloudera Hadoop Package section of BigDataLab Wiki.

### Q) What are the additional services apart from Cloudera services, one can start?
BigDataLab Cloudera Package provides certain add-ons which you can use to improve your big data app development experience. You can deploy following services as separate container along with Cloudera cluster i.e, 

* Apache Spark v2.1 cluster
* Apache Kafka v0.10
* Cassandra v3.0
* Zeppelin v0.7.3

### Q) Why it takes some time to access the services after every resume of the package?
For every resume, it tries to start all containers and runs all services inside containers. So it takes some time (5 or 7 min) to resume services.

### Q) Why Cloudera Manager (CM) UI port changes after every resume of the package?
For every resume, Cloudera package starts all containers and runs all services inside containers and then it port maps the Cloudera manager UI and Hue UI port to any available ports of the host.