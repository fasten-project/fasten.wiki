This page gives the name of Kafka topics that we use for development and production.
Please note that the name of a Kafka topic for the FASTEN project should start with the prefix `fasten.`.

## Development topics
* `maven.packages`: It contains the Maven coordinates.
* `opal_callgraphs`: It contains the generated call graphs in the format of a JSON string.

## Production
* `fasten.maven.cords`: Same purpose as the `maven.packages` topic.
* `fasten.opal.cg`: Same purpose as the `opal_callgraphs`topic.