1. Create a Mesosphere Cluster with at least 3 mesos-master nodes and 2 mesos-slave nodes.
There are some great tutorial about this on [DigitalOcean](https://www.digitalocean.com), you can skip the marathon setup cause we won't be using it.
    * [An Introduction to Mesosphere](https://www.digitalocean.com/community/tutorials/an-introduction-to-mesosphere)
    * [How To Configure a Production-Ready Mesosphere Cluster on Ubuntu 14.04] (https://www.digitalocean.com/community/tutorials/how-to-configure-a-production-ready-mesosphere-cluster-on-ubuntu-14-04)

2. Clone this project on your host machine:
    
    `git clone git@github.com:victorursan/barista-mesos-microservices.git Barista`

3. Run the following command in the terminal in the project folder to create a .jar file for the project:
     
    `sbt assembly` 
  
 This will create in the `/Barista/target/scala-2.11` folder a .jar which you will move on every master node

4. On the master nodes, export the zookeeper config, the command will look something like:
    
    `export ZK=zk://192.168.33.9:2181,192.168.33.10:2181,192.168.33.11:2181/mesos`

5. Make sure you have `JDK 8` on every master node and run the following command:

    `java -jar barista-assembly-0.0.1.jar`
you may have a different jar name. Now the service should start and listen on port :9000

6. Try to connect to the service from your host machine, via the browser

    `192.168.33.9:9000/status`  
(the ip of a master node on witch the service is running)you should se the runtime  