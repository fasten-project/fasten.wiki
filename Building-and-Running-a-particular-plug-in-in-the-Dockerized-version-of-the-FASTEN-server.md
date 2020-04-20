This page describes steps for building and running a Dockerized version of the FASTEN server with a particular FASTEN plug-in.

* First, clone the project into a folder of your interest:

```
https://github.com/fasten-project/fasten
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


