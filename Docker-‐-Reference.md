## ⬇️Pull and list docker images
* Pull image `docker pull nginx:1.23`
* List images `docker images`

## 🏃‍♂️Run containers
* Run container `docker run nginx:1.23` this will pull the image if not already exist locally
* Run a previously created container `docker start <container_id>` or `docker start <container_name>`
* Run container with a specific name `docker run --name my-web-app nginx: 1.23`
* Run container in terminal background `docker run -d nginx:1.23` or `docker run --detach nginx:1.23`
* Run container with port binding ` docker run -d --p host_port:container_port nginx:1.23` use `-p or --publish`

## 📃List, Logs and stopping containers
* List running containers `docker ps`
* List all containers `docker ps -a`
* Print logs of the container `docker logs <container_id>` or `docker logs <container_name>`
* Stop container ` docker stop <container_id>` or `docker stop <container_name>`

## 🏗️Build image
* `docker build --tag my-node-app:1.0.0 <location of the docker file>`


