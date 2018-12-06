# Rebalanser

Create Kafka style consumer groups in other technologies. My first use-case is creating consumer groups with multiple RabbitMQ queues. But Rebalanser is completely technology agnostic and will balance activity over any group of resources across a group of participating nodes. 

## Use cases

- Create Kafka-like "consumer groups" with messaging technologies like RabbitMQ, SQS, etc.
- Consume a group of resources such as file shares, FTPs, S3 buckets between the instances of a scaled out application.
- Create an application cluster that consumes a single resource in a highly available manner. The cluster leader (Coordinator) consumes the single resource and the slaves (Followers) remain idle in backup in case the leader dies.

### Balancing assignment of multiple resources over multiples nodes
![](https://github.com/Rebalanser/wiki/blob/master/images/RebalanserMultipleNodesMultipleResources.png)

### Consuming from a single resource with backup nodes in case of failure
![](https://github.com/Rebalanser/wiki/blob/master/images/RebalanserBackupNodes.png)

## Concepts

Rebalanser will be a suite of code libraries for multiple languages. When a Rebalanser client starts, it acts as a node in a Resource Group. A resource group is a group of nodes that collaborate to consume a group of resources. An example would be like Kafka's consumer groups where a group of consumers consume the partitions of a given topic.

Resource Group = Group of Nodes + Group of Resources

When a node becomes active it notifies the other nodes. One node is the Coordinator and the rest are Followers. The Coordinator has the job to assign resources to nodes. It monitors the coming and going of nodes, as well as changes to the number of resources available to the resource group. When any change happens to the nodes or resources then the Coordinator triggers a rebalancing. 

The rebalancing algorithm depends on the backend. With an RDBMS we use the following:
1. The Coordinator orders all Followers to stop activity.
2. Once activity has stopped the Coordinator distributes the resource identifiers equally between the Followers and itself.
3. The final step is that the Coordinator notifies each Follower of the resources it has been assigned and can start its activity (consuming, reading, writing etc).

With ZooKeeper we can use a faster algorithm as is documented in the rebalanser-net-zookeeper [readme](https://github.com/Rebalanser/rebalanser-net-zookeeper)

Leader election determines who the Coordinator is. If the Coordinator dies, then a Follower takes its place. Leader election and meta-data storage is performed via a consensus service (ZooKeeper, Etcd, Consul) or an RDBMS with serializable transaction support (SQL Server, Oracle, PostgreSQL). All communication between nodes is also performed via this backing meta-data store.

## Languages and Backends
Rebalanser is a suite of code libraries. It must be implemented in your language in order to use it. Also, different backends will be available. 

### .NET
See [this blog post](https://jack-vanlightly.com/blog/2018/7/22/creating-consumer-groups-in-rabbitmq-with-rebalanser-part-1) for instructions on how to use Rebalanser in a C# project.

When you use Rebalanser in a .NET project you'll always use [Rebalanser.Core](https://github.com/Rebalanser/rebalanser-net). This contains the code you'll interact with in your application. You'll also pull in a backend library:
- [C# library for SQL Server - rebalanser-net-mssql](https://github.com/Rebalanser/rebalanser-net-mssql)
- [C# library for ZooKeeper (under development) - rebalanser-net-zookeeper](https://github.com/Rebalanser/rebalanser-net-zookeeper)
- C# lib for Consul (under development)

### Other languages
I will be working on Java, Python and C++ clients soon.

## Contribution
If anyone is interested in this project, then please contact me on jack.vanlightly@gmail.com
