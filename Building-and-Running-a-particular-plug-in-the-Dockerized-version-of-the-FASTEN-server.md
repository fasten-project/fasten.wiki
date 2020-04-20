This page describes steps for building and running a Dockerized version of the FASTEN server with a particular FASTEN plug-in. In the end, an example of building and running OPAL plug-in is provided.

## Instructions

* First, clone the project into a folder of your interest:

```
git clone https://github.com/fasten-project/fasten
```

* Build the project using Maven:
```
cd fasten && mvn clean install
```

* Before building a Docker image, it's sometimes needed to check out whether the Docker image exists. It may also be needed to delete a previous Docker image. Hence use the following command to find the Docker image you are looking for:
```
docker images | grep fasten
```
Note that the name of all the Docker images of the FASTEN project starts the prefix `fasten.*`.

* If needed, use the following command to remove a previous Docker image:
```
docker rmi -f $IMAGE_NAME
```
Replace the `$IMAGE_NAME` with the name of the Docker image of your interest. Note that if you are building a particular plug-in again, you need to remove the plug-in's previous Docker image or give its Docker image a new name in the next step.
* To build a Dockerized version the FASTEN server with a particular plug-in, run the following commands:
```
cd docker
rm plugins/$PLUGIN_NAMES
```
Replace `$PLUGIN_NAMES` with the names of all the plug-ins except the plug-in that you want to run so that there is only one plug-in inside the folder `docker/plugins`.

Execute the following command inside the `docker` folder to build a Docker image:
```
docker build -t fasten.server.$NAME -f server/Dockerfile .
```
Replace the `$NAME` with the name of your plug-in. A short and descriptive name is recommended.

* To run the Dockerized version of the FASTEN server with the plug-in of your interest, run the following command:
```
docker run --user $(id -u):$(id -g) --network="host" -d fasten.server.$NAME -k localhost:30001
```
Replace `fasten.server.$NAME` with the name you specified in the previous step.
Also, note that if you would like to change the default Kafka topic of the plug-in or pass DB credentials, check out the guide [here](https://github.com/fasten-project/fasten/wiki/Creating-a-Debugging-Environment-for-Development#development).

* To check the status of the Docker container that you have launched, execute the following command:
```
docker ps -a | grep "fasten.server.$NAME"
```
Again, replace `fasten.server.$NAME` with the name of your Docker image. The command shows the container ID and status of your own Docker image.

* At times, it's needed to check out the logs of the instance of the FASTEN server that you've launched. To do so, run below command:
```
docker logs $CONTAINER_ID
```
Replace `$CONTAINER_ID` with the container ID of your own Docker image, which is obtained in the previous step.

## Example
This is an example of building and running OPAL plug-in within a Dockerized version of the FASTEN server:
```
git clone https://github.com/fasten-project/fasten
cd fasten && mvn clean install
docker rmi -f fasten.server.opal
cd docker
rm plugins/metadata-plugin-0.0.1-SNAPSHOT-with-dependencies.jar plugins/dummy-analyzer-0.0.1-SNAPSHOT-with-dependencies.jar plugins/javacg-wala-0.0.1-SNAPSHOT-with-dependencies.jar
docker build -t fasten.server.opal -f server/Dockerfile .
docker run --user $(id -u):$(id -g) --network="host" -d fasten.server.$NAME -k localhost:30001 -t '{"OPAL":  {"consumer":  "fasten.mvn.pkg", "producer": "fasten.opal.cg.1"}}'
docker ps -a | grep "fasten.server.opal"
```
