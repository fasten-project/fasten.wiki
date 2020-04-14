
On this page, I explain how to set up a debugging environment for the FASTEN repository. At the time of this writing, the debugging env. consists of a Maven crawler and the FASTEN server which generates call graphs.

The guide has the following sections:
* [Requirements](#requirements)
* [Installation](#installation)
* [Datasets](#datasets)
* [Metadata Database Setup](#metadata-database-setup)
* [Usage](#usage)
* [Development](#development)

# Requirements
In order to develop and run the current pipeline of the FASTEN, you need to meet the following requirements:
* A Unix-like OS (e.g. macOS or Ubuntu)
* An editor ([IntelliJ](https://www.jetbrains.com/idea/download/) IDE is recommended.)
* [Git](https://git-scm.com/downloads)
* [Java 11](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html) (JDK)
* [Apache Maven](http://maven.apache.org/install.html)
* [Python 3.5](https://www.python.org/downloads/) or newer (**Optional**)
* [Apache Kafka](https://kafka.apache.org/downloads.html)
* [Docker](https://docs.docker.com/)
* [kafkacat utility](https://github.com/edenhill/kafkacat) (**Optional**)
* [PostgreSQL 12](https://www.postgresql.org/download)

# Installation
In order to test the current pipeline, you need to install the Maven crawler and the FASTEN server which are explained as follows:
## Maven crawler
1. First, clone the project:
```
git clone https://github.com/fasten-project/mvn-crawler.git && cd mvn-crawler/mvn_crawler
```
2. Build the Docker image of the crawler:
```
docker build -t maven_crawler .
```

## FASTEN server
1. Clone the FASTEN repository:
```
git clone https://github.com/fasten-project/fasten && cd fasten
```
2. Build the project using Maven:
```
mvn clean install
```
3. Build the Docker image of the FASTEN server:
```
cd docker && docker build -t fasten-server-dev -f server/Dockerfile .
```

# Datasets
Before using the FASTEN server or developing, you should have some input data. Please check out the README file [here](https://github.com/fasten-project/fasten/tree/master/dataset#datasets) for how to load a pre-made dataset. 

# Metadata Database Setup
In order to use Metadata Plugin which will populate metadata database with records, you need to install PostgreSQL 12+ database with appropriate schema.
1. Install PostgreSQL 12+ (here are tutorials on how to do it on [macOS](https://www.enterprisedb.com/postgres-tutorials/installation-postgresql-mac-os) and on [Linux](https://computingforgeeks.com/install-postgresql-12-on-ubuntu))
2. Run the SQL file to create the metadata database schema:
```
cd analyzer/metadata-plugin/src/main/resources
psql -U $username -d $db_name -f metadata_db_init.sql
```

Replace `$username` and `$db_name` with your PostgreSQL's username and database name, respectively.
_You should see `CREATE TABLE`  and `CREATE INDEX` printed 6 times each_

Now everything should be set up and you can run the FASTEN server as described in the [Development](#development).

# Usage
This section shows how to generate call graphs using the Maven crawler and the FASTEN server. To do so, follow the below steps:
1. Run the Docker image of the crawler to extract Maven coordinates (on macOS):
```
docker run --it maven_crawler --m "https://repo1.maven.org/maven2/" --p "./maven2" --q q_items.txt --c 5 --t maven.packages --h host.docker.internal:9092 --l 25
```
The above example extracts 25 Maven coordinates. Please check out the crawler's [README](https://github.com/fasten-project/mvn-crawler/tree/master/mvn_crawler#docker) file on how to extract Maven coordinates without limitation or how to run it on Linux.

2. To start the FASTEN server (on macOS), run its Docker image as follows:
```
docker run -it fasten-server-dev -k host.docker.internal:9092
```
Check out this [page](https://github.com/fasten-project/fasten/tree/master/docker#run-docker-images) for running the FASTEN server on a Linux system.

You may want to run the following command to see the generated call graphs:
```
kafkacat -b localhost:9092 -t opal_callgraphs
```

# Development
If you have made changes to the FASTEN plug-ins and want to see the output of the FASTEN server, follow the below steps:
1. Build the project again:
```
mvn clean install
```
2. Run the FASTEN server:
```
cd docker/server
java -jar server-0.0.1-SNAPSHOT-with-dependencies.jar -p ../plugins/
```

## Overriding the default topics of the plug-ins
A FASTEN plug-in may have a default Kafka topic to consume from. However, it is possible to override the default Kafka topic of a plug-in. To do so, you need to pass a JSON file (say `topics.json`) to the FASTEN server as follows:

```
java -jar server-0.0.1-SNAPSHOT-with-dependencies.jar -p ../plugins/ -t topics.json
```

An example of a valid JSON file is shown below:

```
{
    "OPAL": {"consumer": "fasten.mvn.pkg", "producer": "fasten.opal.cg.3"},
    "MetadataDBExtension": {"consumer": "fasten.opal.cg.2"}
}
```

- The keys of the JSON file are the names of the plug-ins, which are pre-defined. However, you can change the values which are the names of Kafka topics.
- Depending on whether a plug-in is a Kafka producer and/or a Kafka consumer, you need to specify a topic for both  `consumer` and `producer` fields or either of them.
- The `-t` argument also accepts a one-line JSON string. An example: `-t '{"OPAL": {"consumer": "fasten.mvn.pkg", "producer": "fasten.opal.cg.3"}}'`

## Plug-ins with DB connection
The FASTEN server can load plug-ins with a DB connection like metadata DB. However, you need to pass the DB credentials to the CLI of the FASTEN server as shown below:

```
java -jar server-0.0.1-SNAPSHOT-with-dependencies.jar -p ../plugins/ -d jdbc:postgresql:$DB_NAME -u $DB_USER -pw $PASSWORD 
```

- $DB_NAME: The name of a PostgreSQL database
- $DB_USER: A username
- $PASSWORD: The password for the given username