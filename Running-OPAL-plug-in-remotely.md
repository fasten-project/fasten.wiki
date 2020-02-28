This page describes how to run the OPAL plug-in remotely and independently (without the FASTEN server). This sometimes needed to run the plug-in on powerful clusters for generating a very large call graph.

1- First, go to `analyzer/javacg-opal`. Uncomment the `slf4j` dependency in the POM file of the OPAL module. Then, build the module as follows:
```
mvn clean install
```
2- Go to `docker/plugins/` and run the plug-in using the following command:
```
```