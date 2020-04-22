This page describes essential and helpful commands for Kafka, Docker and Kubernetes, which we have been using in the FASTEN project.

# Content
- [Kafka](#kafka)
  - [Listing all the Kafka topics](#listing-all-the-kafka-topics)
  - [Creating a Kafka topic](#creating-a-kafka-topic)
- Docker
- Kubernetes

# Kafka
Before running the below Kafka commands, make sure that you are using the right port for Kafka bootstrap servers or Zookeeper. Here, it is assumed that you are running the commands on the clusters of the FASTEN project.

## Listing all the Kafka topics
```
kafka-topics --list --zookeeper localhost:30004
```

## Creating a Kafka topic
```
kafka-topics --create --zookeeper localhost:30004 --replication-factor 2 --partitions 10 --topic fasten.test
```
This creates a Kafka topic the name of `fasten.test` and 10 partitions. Note that the name of a Kafka topic should start with the prefix `fasten.` if you're a FASTEN developer.