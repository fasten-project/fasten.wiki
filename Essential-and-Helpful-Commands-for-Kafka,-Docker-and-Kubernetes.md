This page describes essential and helpful commands for Kafka, Docker and Kubernetes, which we have been using in the FASTEN project.

# Content
- [Kafka](#kafka)
  - [Listing all the Kafka topics](#listing-all-the-kafka-topics)
  - [Creating a Kafka topic](#creating-a-kafka-topic)
  - [Deleting a Kafka topic](#deleting-a-kafka-topic)
  - [Info of a Kafka topic](#info-of-a-kafka-topic)
  - [Altering the number of partitions of a Kafka topic](#altering-the-number-of-partitions-of-a-kafka-topic)
- [Docker](#docker)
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

## Deleting a Kafka topic
```
kafka-topics --zookeeper localhost:30004 --delete --topic topic-name
```
Replace `topic-name` with the name of the Kafka topic you want to delete.

## Info of a Kafka topic
```
kafka-topics --describe --zookeeper localhost:30004 --topic topic-name
```
Replace `topic-name` with the name of the Kafka topic you want to know about its number of partitions, leaders and etc.

## Altering the number of partitions of a Kafka topic
```
kafka-topics --alter --zookeeper localhost:30004 --topic fasten.test --partitions 20
```
This increases the number of partitions of the topic `fasten.test` to 20. Change the example topic to your desired Kafka topic as well as the number of partitions.


# Docker