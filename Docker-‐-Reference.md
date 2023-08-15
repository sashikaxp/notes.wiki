## ⬇️Pull and list docker images
* Pull image `docker pull nginx:1.23`
* List images `docker images`

## 🏃‍♂️Run containers
* Run container 
```D
docker run nginx:1.23
``` 
this will pull the image if not already exist locally
* Run a previously created container 
```D
docker start <container_id>
``` 
or 
```D
docker start <container_name>
```
* Run container with a specific name 
```D
docker run --name my-web-app nginx: 1.23
```
* Run container in terminal background 
```D
docker run -d nginx:1.23
``` 
or 
```D
docker run --detach nginx:1.23
```
* Run container with port binding 
```D 
docker run -d -p host_port:container_port nginx:1.23
``` 
use `-p or --publish`
* Run container with environment variables
```D
   docker run -d -p 27017:27017 \
       -e MONGO_INITDB_ROOT_USERNAME=admin \
       -e MONGO_INITDB_ROOT_PASSWORD=password \
       --net my-app-network \
       mongo:latest
```

## 📃List, Logs and stopping, removing containers
* List running containers `docker ps`
* List all containers `docker ps -a`
* Print logs of the container `docker logs <container_id>` or `docker logs <container_name>`
* Stop container ` docker stop <container_id>` or `docker stop <container_name>`
* Remove container `docker rm <container_id>`
* Remove image `docker rmi <image_id>`

## 🏗️Build image
* `docker build --tag my-node-app:1.0.0 <location of the docker file>`
## Terminal in container
```D
docker exec -it <container_id> /bin/bash
```
  

