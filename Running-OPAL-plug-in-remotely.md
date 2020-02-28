This page describes how to run the OPAL plug-in independently in a remote server (without the FASTEN server). This may be needed to run the plug-in on powerful clusters for generating a very large call graph.

1- First, go to `analyzer/javacg-opal`. Uncomment the `slf4j` dependency in the POM file of the OPAL module. Then, build the module as follows:
```
mvn clean install
```
2- Go to `docker/plugins/` and run the plug-in using the following command:
```
java  -Xmx64g -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=1233 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -jar javacg-opal-0.0.1-SNAPSHOT-with-dependencies.jar -c ai.h2o:sparkling-water-package_2.11:3.26.8-2.4
```
The above command produces a call graph for the Maven coordinate `ai.h2o:sparkling-water-package_2.11:3.26.8-2.4`.

3- You can also run [VisualVM](https://visualvm.github.io/) tool for profiling and monitoring the OPAL plug-in while generating a call graph. Please reach out to me (@mir-am) for helping you setting up remote connection for the VisualVM.