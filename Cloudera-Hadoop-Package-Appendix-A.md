# Appendix A

## A.1 Help Commands

1. Get list of running containers - 
```sh
sh> docker ps
```

2. Get network name of the Cloudera Cluster -
```sh
sh> docker inspect <cloudera-container-name>
```
Inside “NetworkSettings.Networks” you will find network name to which the container is attached.

3. Find IP of your container by inspecting the container - 
```sh
sh> docker inspect <container-name>
```
You will find container’s IP under network section named “IPAddress”. This is required to get subnet/IP range of the Cloudera network.

## A.2 Adding Cassandra to your Cloudera cluster
```sh
sh> docker run -dit --name hl-cassandra -p 7789:22 -p 7000:7000 -p 7001:7001 -p 7199:7199 -p 9042:9042 -p 9160:9160 --hostname hl-cassandra --network <cloudera-docker-network-name> bigdatalabs/cassandra:3.0
```

## A.3 Adding Zeppelin to your Cloudera cluster
```sh
sh> docker run -dit --name hl-zeppelin -p 8080:8080 -p 7788:22  --hostname hl-zeppelin --network <cloudera-docker-network-name> bigdatalabs/zeppelin_cloudera
```

## A.4 Adding Apache Kafka to your Cloudera cluster
```sh
sh> docker run -dit --name hl-kafka-server --network <cloudera-docker-network-name> -p 7777:22 -p 9092:9092 -p 2181:2181 --hostname hl-kafka-server -e ADVT_LISTENER=<cloudera-host-ip> bigdatalabs/kafka_cloudera
```

## A.5 Adding Spark 2.1 to your Cloudera cluster
```sh
sh> docker run -dit --ip <slave1-ip> --name hl-spark-slave1 --network <cloudera-docker-network-name> -p 7771:22 --hostname hl-spark-slave1 bigdatalabs/spark_slave_cloudera

sh> docker run -dit --ip <slave2-ip> --name hl-spark-slave2 --network <cloudera-docker-network-name> -p 7772:22 --hostname hl-spark-slave2 bigdatalabs/spark_slave_cloudera

sh> docker run -dit --name hl-spark-master --network <cloudera-docker-network-name> -p 8888:8080 -p 7770:22 --ip <master-ip> -e MASTER=<master-ip> -e SLAVES=<slave1-ip>,<slave2-ip> --hostname hl-spark-master bigdatalabs/spark_master_cloudera
```
Here one has to specify “master-ip”, “slave1-ip” & “slave2-ip” by him/her self by checking Cloudera docker network IP range(which IP is not used ). This is required as spark master has to know the slave ip address.

#### Note: Keep IPs on the same subnet as in `<cloudera-docker-network-name>`.

#### Note: Adding service like Zeppelin, Kafka, Cassandra, and Spark doesn’t mean that it gets integrated to Cloudera manager. These services start as a separate container on your host.
