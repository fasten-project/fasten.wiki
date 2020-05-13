This page gives the name of Kafka topics and their content description.
Please note that the name of a Kafka topic for the FASTEN project should start with the prefix `fasten.`.

## Plugin topics
Each FASTEN plugin has 2 Kafka topics it produces - **stdout** and **stderr**. Every records that is processed successfully is added to the payload of the message and is written to **stdout** Kafka topic. If a plugin encounters an error from which it can not recover, all the information about the error is written to **stderr** topic. Following are the names of **stdout** and **stderr** topics:
- `fasten.<plugin-name>.out` 
- `fasten.<plugin-name>.err`

## Maven coordinates topics
FASTEN plugins consume Maven coordinates from Kafka topics with the following names:
- `fasten.mvn.*`