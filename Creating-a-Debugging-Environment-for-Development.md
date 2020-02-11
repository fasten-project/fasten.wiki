
On this page, I explain how to set up a debugging environment for the FASTEN repository. At the time of this writing, the debugging env. consists of a Maven crawler and the FASTEN server which generates call graphs.

The following guide has three sections:
* Requirements
* Installation
* Usage
* Development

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

# Installation
In order to test the current pipeline, you need to install the Maven crawler and the FASTEN server which are explained as follows:
## Maven crawler
1. First, run the following the command:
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

# Usage
This section shows how to generate call graphs using the Maven crawler and the FASTEN server. To do so, follow the below steps:
1. Run the Docker image of the crawler to extract Maven coordinates (on macOS):
```
docker run --it maven_crawler --m "https://repo1.maven.org/maven2/" --p "./maven2" --q q_items.txt --c 5 --t maven.packages --h host.docker.internal:9092 --l 25
```
The above example extracts 25 Maven coordinates. Please check out the crawler's [README](https://github.com/fasten-project/mvn-crawler/tree/master/mvn_crawler#docker) file on how to extract Maven coordinates without limitation or how to run it on Linux.

2. To start the FASTEN server (On macOS), run its Docker image as follows:
```
docker run -it fasten-server-dev -k host.docker.internal:9092
```
Check out this [page](https://github.com/fasten-project/fasten/tree/master/docker#run-docker-images) for running the FASTEN server on a Linux system.