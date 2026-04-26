Introductions-

# Docker

> - [docker run](docker.md#1-run-applicationrunning-a-docker-container)

> image - blue print of container

> container - it is instance of image

> docker client - Docker CLI /Docker compose

> docker hub - docker registry where we can keep the docker images

![docker image](/images/docker.png)
## 1. run application(running a docker container)

```
$ docker run hello-world
```

## 2. Dockerfile example
```
FROM python:3.13

WORKDIR /app

COPY . .

ENTRYPOINT ["python", "app.py"]
```

## 3. build a docker image

```
$ docker build -t my-python-app . 
```

## 4. available docker images
```
$ docker images
```
## 5. currently running docker containers
```
$ docker ps
```
## 6. run the app
```
$ docker run my-python-app
```

## steps to push docker conatiner to docker repository

```
$ docker login
```

```
$ docker tag my-python-app ranjitkumarkiit/my-python-app
```

```
$ docker push
```


## 7. cleanup of docker container and images

```
$ docker rm -f my-python-app
```

list out all container
```
$ docker ps -a 
```

```
$ docker rmi <image_id>/<image_name>
```

```
$ docker rm <docker_container_id>/<docker_container_name>
```

