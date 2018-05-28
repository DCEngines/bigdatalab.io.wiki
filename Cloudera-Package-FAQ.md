# FAQ

### Q) What is Cloudera package that BigDataLab is providing?
Cloudera Package is a single-host, multi-node containers deployment of CDH 5.14.x and Cloudera Manager 5.14.x. It provides a 4 node ( every node is a docker container) Cloudera cluster with a container which is named as a primary node which has Cloudera Manager and other containers, named as secondary nodes, which Cloudera manager manages.

One can also start additional services as separate containers apart from the services provided by Cloudera. To know more, check out the BigDataLab Wiki.

### Q) How to access cloudera container terminal?
One can ssh into a container by running following command:
```sh
sh> ssh root@<services_host_ip> -p <container-ssh-port>
```

**For Example**: one can access cm container bash by ssh-ing into container as:
```sh    
sh> ssh root@<services_host_ip> -p 15000
```

### Q) What version of Cloudera Manager is deployed? What are the versions of services in CM package?
Please refer to **Containers & Ports Details** and **Cloudera Services List** of Cloudera Hadoop Package section of BigDataLab Wiki.

 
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
You can do that using IP-tables
```sh
sh> iptables -t nat -A  DOCKER -p tcp --dport <host-port> -j DNAT --to-destination <container-ip>:<container-port>
```


### Q) How to resolve resource crunch errors?
Go to the Resources page on each host to see how much resource each service is using. You can lower the number of resources used by each service by going to the configuration tab and changing it.

Ideally, you should only run the services you require. This would avoid resource crunch problems.

### Q) What all I get If I purchase Cloudera Package?
Cloudera package comes with 4 nodes ( every node is a docker container ) Cloudera cluster running on a single host. It runs on a docker bridge network. There are services like Hive, HDFS, Yarn, Spark which come preconfigured in individual containers. Node-1 is the primary node and Cloudera manager is running here alongside other services while other nodes are secondary nodes where other big data tools are deployed.

For more information, read BigDataLab Wiki.

### Q) Where can I access different services in Cloudera package?
One can see all Cloudera services(not additional services) on Cloudera manager UI. And can access a service by going to the specific Cloudera container where that service is running.

One can ssh into a container by running following command:
```sh
sh> ssh root@<services_host_ip> -p <container-ssh-port>
```

**For Example**: one can access cm container bash by ssh-ing into container as:
```sh    
sh> ssh root@<services_host_ip> -p 15000
```

#### Note: run the above command on Cloudera host.
    
### Q) Why it takes some time to access the services after every resume of the package?
For every resume, it tries to start all containers and runs all services inside containers. So it takes some time (5 or 7 min) to resume services.

### Q) How to resolve frequent disconnectivity of VPN?
There can various reason for disconnectivity of VPN. Some of them are:
1. If you are getting below message in the Openvpn logs
 
   `"openvpn [SV4ServerCert] Inactivity timeout (--ping-restart), restarting"`
   
   That means network bandwidth is low so it is getting disconnected after the inactive timeout. For this issue,    increase the Keepalive parameters in the Openvpn client file(.ovpn file). Add below line in the Openvpn client file  

   > keepalive 60 600

2. Running two Openvpn clients on the same machine. make sure the that you been connected with only one VPN.