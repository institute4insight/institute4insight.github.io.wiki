
[Apache Kafka](https://kafka.apache.org) is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications.

## Connection
| Service | Host | Port|
|---------|------|-----|
| Kafka   | `compute-9` | 9092 |
| Zookeeper | `compute-9` | 2181 |


## Version
| Package | Version | Location |
|---------|---------|----------|
|Apache Kafka| 2.7.0| `/opt/bdp/kafka_2.13-2.7.0` |
|Scala | 2.13 | `/usr/bin/scala` |
|Java | 11 | `/usr/lib/jvm/jre-11-openjdk` | 


## Testing 
1. Create a new topic "probierTest"
   ```/opt/bdp/kafka_2.13-2.7.0/bin/kafka-topics.sh --create --zookeeper compute-9:2181 --replication-factor 1 --partitions 1 --topic probierTopic```
2. List all available topics
   ```/opt/bdp/kafka_2.13-2.7.0/bin/kafka-topics.sh --list --zookeeper compute-9:2181```
3. Start produce test script ```/opt/bdp/kafka_2.13-2.7.0/bin/kafka-console-producer.sh --broker-list compute-9:9092 --topic probierTopic```
  You should see a prompt ">". Type some text messages, hit "Enter"
4. Open a new terminal for the consumer. Start consumer script ```/opt/bdp/kafka_2.13-2.7.0/bin/kafka-console-consumer.sh --bootstrap-server compute-9:9092 --topic probierTopic --from-beginning```

## Setup Notes for System Administrator

1. Install Java JDK 11 `yum -y install`
2. Install Scala 2.13
      1. Download RPM `scala-2.13.8.rpm` from https://www.scala-lang.org/download/scala2.html
      2. Copy RPM file to the respective compute nodes via `scp`
      2. Install with `yum -y localinstall scala-2.13.8.rpm` on the compute nodes
3. Download Kafka binary package from https://archive.apache.org/dist/kafka/2.7.0/
3. Follow steps at to create `systemd` services for Zookeeper and Kafka https://tecadmin.net/install-apache-kafka-centos-8/ 

## References:
* Getting started with Apache Kafka in Python https://towardsdatascience.com/getting-started-with-apache-kafka-in-python-604b3250aa05
* https://www.scala-lang.org/download/scala2.html
* https://archive.apache.org/dist/kafka/2.7.0/
* https://tecadmin.net/install-apache-kafka-centos-8/
* https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Linux.html
