
# Deployment

### Prerequisite

1. OS:
Ubuntu 18.04

1. Install docker
```bash
sudo apt update
sudo apt install docker.io
```
Or check the following guide.
https://docs.docker.com/install/linux/docker-ce/ubuntu/

### Get the docker images

All the docker images ready for use are uploaded to DockerHub.
https://hub.docker.com/repository/docker/ouankou/rds
The images contain all tools with proper configuration. Because Flask code could be updated frequently, they are not included in the docker image. Instead, they should be mounted into the docker container.

#### Metaservice
```bash
sudo docker pull ouankou/rds:metaservice
```
#### ThreadSanitizer
```bash
sudo docker pull ouankou/rds:threadsanitizer
```
#### Archer
```bash
sudo docker pull ouankou/rds:archer
```
#### Intel Inspector
```bash
sudo docker pull ouankou/rds:inspector
```

### Create a container

ThreadSanitier is taken as an example to show how to use the docker image.

#### ThreadSanitizer usage

Follow the official guide or other instructions.

https://clang.llvm.org/docs/ThreadSanitizer.html

https://github.com/RaceDetectionService/RaceDetectionService_Server/blob/master/tools_output/README.md

#### Flask development

Flask framework under python3 has been installed in the docker image.
For now, we could manually mount or download the source code of Flask server into the container and run it.
Please make sure the Flask server is running correctly on the local machine. If it doesn't work individually, it won't work inside the docker as well.

To deploy the Flask server, we also need to map the host port to the docker container port.
For example, assume we have an available Flask server running on the port 5000 in the container. The port 5001 on the host is assigned to the microservice. While creating the container, the port mapping is needed as follows.

```bash
# assume Flask source code is located in $HOME/flask
sudo docker run -it -p 5001:5000 --name rds_tsan -v $HOME/flask:/opt/flask ouankou/rds:threadsanitizer bash
```

So far, we only have a dummy Flask server, which can't work as expected yet (API calls, passing files, JSON, etc). To use this dummy Flask server, mount `src/metaservices/flask` into the container.

Then inside the containe, start the Flask server.
```bash
cd /opt/flask
export LC_ALL=C.UTF-8
export LANG=C.UTF-8
# export FLASK_APP=Flask_TSan.py
# use dummy server instead
export FLASK_APP=terminal.py
flask run --host=0.0.0.0
```

Finally, on the host browser, we can access the microservice at `127.0.0.1:5001`. For other external machines, it can be accessed at `<host_ip>:5001`.

### Start/Restart/Stop/Delete a container

```bash
sudo docker start rds_tsan
sudo docker restart rds_tsan
sudo docker stop rds_tsan
sudo docker rm rds_tsan
```

### Enter a container
After creating a container, run the following command to enter it for debugging or something else.
```bash
sudo docker exec -it rds_tsan bash
```


