This page contains information about the organisation of the FASTEN Kafka cluster.

## General information

* Kafka runs on a 3 node cluster, consisting of machines `delft`, `samos` and `goteborg`, on port `9092`. Any client can connect on any of the machines. Zookeeper (a requirement for Kafka) runs on the same machines on port `2181`.
* Kafka is configured with 2-way replication: each topic partition is replicated on 2 random machines.
* All contents in the FASTEN Kafka Topics is formatted in JSON.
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

FASTEN plug-ins process data from input topics (👆) or other plug-ins and produce 2 outputs:

- `fasten.<plugin-name>.out`: Normal output
- `fasten.<plugin-name>.err`: Output in case an error occurred

To enable plug-ins to efficiently exchange information, all plug-ins use specific message formats (👇) for their `.out` and `.err` topics, respectively. The actual plug-in output or error message must be contained in the `payload` field. 

The `input` field contains a copy of the input message that lead to the particular output. This is to help debugging and enable traceability across the production chain. As input messages can be very big (e.g., callgraphs), the processing plug-in must judiciously shave the contents of the `input` field with the goal of minimising the size of the total message, while not loosing any traceability information.

#### Generic output message format
```json
{
    "plugin_name": "PluginName", 
    "plugin_version": "0.0.1",
    "input": {...},
    "created_at": 234,            // Epoch timestamp of message creation
    "payload": {...}
}
```

#### Generic error message format

```json
{
    "plugin_name": "PluginName",
    "plugin_version": "0.0.1",
    "input": {...},
    "created_at": 123,        // Epoch timestamp of message creation
    "err": {...}
}

```
