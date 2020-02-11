
On this page, I explain how to set up a debugging environment for the FASTEN repository. At the time of this writing, the debugging env. consists of a Maven crawler and the FASTEN server which generates call graphs.

The following guide has three sections:
* Requirements
* Installation
* Development

# Requirements
In order to develop and run the current pipeline of the FASTEN, you need to meet the following requirements:
* A Unix-like OS (e.g. macOS or Ubuntu)
* [Git](https://git-scm.com/downloads)
* [Java 11](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html) (JDK)
* [Apache Maven](http://maven.apache.org/install.html)
* [Python 3.5](https://www.python.org/downloads/) or newer
* [Apache Kafka](https://kafka.apache.org/downloads.html)
* [Docker](https://docs.docker.com/)
* [kafkacat utility](https://github.com/edenhill/kafkacat)