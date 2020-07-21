This page contains information about the organisation of the FASTEN Kafka cluster.

## General information

* Kafka runs on a 3 node cluster, consisting of machines `delft`, `samos` and `goteborg`, on port `9092`. Any client can connect on any of the machines. Zookeeper (a requirement for Kafka) runs on the same machines on port `2181`.
* Kafka is configured with 2-way replication: each topic partition is replicated on 2 random machines.
* All FASTEN topics are prefixed with `fasten.*`. Do not touch other topics on the same cluster.

#### Things to consider when creating topics

* The number of partitions dictate how many parallel consumers can read from it. For topics that need high parallelism downstream (e.g., call graph generation), consider at least 30 partitions.

* Too many partitions will mean that Kafka will spend too much time rebalancing consumer groups if a processing node fails. To avoid cascading failures consider increasing the `max.poll.interval.ms` in your consumer group configurations. Also, choose the number of partitions wisely.

* Avoid replication for ephemeral topics, i.e., one-off topics, debug topics etc.

## Input topics

Processing in FASTEN is triggered by new data arriving on a Kafka topic. The input topics are therefore at the beginning of the processing chain. 

#### `fasten.mvn.full.rnd`

Contains information about Maven artefact co-ordinates, collected by the [libraries.io](https://libraries.io) project, version [1.6.0](https://zenodo.org/record/3626071).
```javascript
{
  "groupId": "org.glassfish.jersey.ext.rx",   // Maven group id
  "artifactId": "jersey-rx-client-rxjava2",   // Maven artifact id
  "version": "2.26-b07",                      // Version
  "date": 1498824450                          // Publication timestamp (on Maven)
}
```

#### `fasten.mvn.pkg`
Contains information about Maven artefact co-ordinates, collected by the [FASTEN Maven crawler](https://github.com/fasten-project/mvn-crawler)

```javascript
{
  "groupId": "com.worldpay.api.client",    // Maven group id
  "artifactId": "worldpay-client-common",  // Maven artifact id
  "version": "0.0.5",                      // Version
  "date": 1446840840,                      // Publication timestamp (on Maven)
  "url": "https://repo1.maven.org/[...]/worldpay-client-common-0.0.15.pom" // URL of the POM file
}
```


## Plugin topics
Each FASTEN plugin produces 2 Kafka topics - **stdout** and **stderr**. Every record that is processed successfully is added to the payload of the message and is written to **stdout** Kafka topic. If a plugin encounters an error from which it can not recover, all the information about the error is written to **stderr** topic. Following are the names of **stdout** and **stderr** topics:
- `fasten.<plugin-name>.out` 
- `fasten.<plugin-name>.err`

### Messages format
```json
{
    "plugin_name": "MetadataDBExtension",
    "plugin_version": "0.0.1",
    "input": {
        "groupId": "org.slf4j",
        "artifactId": "slf4j-api",
        "version": "1.7.29",
        "date": "1127187840"
    },
    "created_at": 234,
    "payload": {}
}
```
Figure 1. STDOUT message

```json
{
    "plugin_name": "OPAL",
    "plugin_version": "0.0.1",
    "input": {
        "groupId": "org.slf4j",
        "artifactId": "slf4j-api",
        "version": "1.7.29",
        "date": "1127187840"
    },
    "created_at": 123,
    "err": {
        "msg": "error message",
        "stacktrace": [
            "java.base/sun.net...",
            "java.base/sun.net...",
            "eu.fasten.analyzer..."
        ],
        "error": "FileNotFoundException"
    }
}

```
Figure 2. STDERR message.

## Maven coordinates topics
FASTEN plugins consume Maven coordinates from Kafka topics with the following names:
- `fasten.mvn.*`