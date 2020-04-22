This page describes essential and useful commands for Kafka, Docker and Kubernetes, which we have been using in the FASTEN project.

# Content
- [Kafka](#kafka)
  - [Listing all the Kafka topics](#listing-all-the-kafka-topics)
  - [Creating a Kafka topic](#creating-a-kafka-topic)
  - [Deleting a Kafka topic](#deleting-a-kafka-topic)
  - [Info of a Kafka topic](#info-of-a-kafka-topic)
  - [Altering the number of partitions of a Kafka topic](#altering-the-number-of-partitions-of-a-kafka-topic)
  - [Listing Kafka consumer groups](#listing-kafka-consumer-groups)
  - [Checking the status of a consumer group](#checking-the-status-of-a-consumer-group)
  - [Resetting the offsets of a consumer group](#resetting-the-offsets-of-a-consumer-group)
- [Docker](#docker)
  - [Listing Docker images](#listing-docker-images)
  - [Listing Running Docker containers](#listing-running-docker-containers)
  - [Building a Docker image](#building-a-docker-image)
  - [Starting a Docker container](#starting-a-docker-container)
  - [Tagging a Docker image](#tagging-a-docker-image)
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

## Listing Kafka consumer groups
```
kafka-consumer-groups  --list --bootstrap-server localhost:30001
```

## Checking the status of a consumer group
```
kafka-consumer-groups --bootstrap-server localhost:30001 --group my-consumer-group --describe
```
Replace the `my-consumer-group` with the name of your consumer group.

## Resetting the offsets of a consumer group
```
kafka-consumer-groups --bootstrap-server localhost:30001 --group my-consumer-group --reset-offsets --to-earliest --topic my-topic --execute
```
Replace the `my-consumer-group` and `my-topic` with the name of your consumer group and your topic, respectively.


# Docker
## Listing Docker images
```
docker images
```

## Listing Running Docker Containers
```
docker ps -a
```

## Building a Docker image
```
docker build -t image-name -f docker-file .
```
Replace the `image-name` with your desired name and change `docker-file` to the path of your Docker file.

## Starting a Docker container
```
docker run -d image-name
```
Replace `image-name` with the name of the Docker image that you want to run.

## Tagging a Docker image
This command is useful when you want to publish your Docker image on Dockerhub.
```
docker tag image-tag yourhubusername/image-name
```
Replace `image-tag` and `yourhubusername` with the tag of your Docker image and your Dockerhub username, respectively. Use the `docker images` to find the tag.

