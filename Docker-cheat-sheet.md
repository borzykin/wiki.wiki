### Contents: 
* [Pulling/Running containers (and images)](#pushpull)
* [Stopping/Removing container (and images)](#stoprm)
* [Mapping ports and volumes](#mapping)
* [Getting container info](#infos)
* [Dockerfile](#dfile)
* [Environment variables](#env)
* [Networking](#netw)
* [Docker-compose example](#compose)

***
<a name="pushpull"></a>
Pull container  
`docker pull nginx`  
Run container (-d) in detached mode (will pull if not downloaded yet) with name=nginx (used for networking stuff).  
`docker run --name nginx -d nginx`  
Run container in interactive mode (e.g ubuntu's bash console)  
`docker run -it ubuntu bin/bash`  
Pull all versions of image  
`docker pull -a ibmcom/guestbook`  
Run container in interactive mode (e.g ubuntu's bash console)  
`docker run -it ubuntu bin/bash`  
To execute command in running container (withou switching to it)  
`docker exec 4bed91bdf872 cat etc/hosts`  
***
<a name="stoprm"></a>
To stop container (by part of ID)  
`docker stop 34fdff`  
To remove container (with space divider can remove sevaral)  
`docker rm 34fdff a452aa 5acdfa`  
To remove image (by part of ID)  
`docker rmi ad4cfc`  
<a name="infos"></a>
Info about container:  
`docker inspect blissull_hopper`  
Get container logs:  
`docker logs blissull_hopper`    
Get image base OS infO:  
`docker run python:3.6 cat /etc/*release* `
***
<a name="mapping"></a>
Port mapping -> host's 80 port to 5000 of container and (host 443 to 5001 container):  
`docker run -p 80:5000 -p 443:5001 mywebapp/container`  
Volume mapping (map dir on docker host to dir inside container):    
`docker run -v /opt/data:/var/lib/mysql mysql`   
Stuff is stored in var/lib/docker  
***
<a name="dfile"></a>
Dockerfile example ([docs](https://docs.docker.com/engine/reference/builder/)):  
```
FROM ubuntu

RUN apt update
COPY user-microservice-0.2.1.jar /opt/user-microservice-0.2.1.jar
EXPOSE 8080/tcp
ENV MY_NAME="John Doe"

ENTRYPOINT java -jar /opt/user-microservice-0.2.1.jar
```
Build and publish container  
```
docker build .
docker tag <local-image-id> ob/eloapp:latest
docker push ob/eloapp:latest
OR
docker build -t foo . && docker run -it foo
```
***
<a name="env"></a>
Env variables. Set during run:  
```
docker run -e APP_PORT=443 ob/eloapp:latest
```
Find env variable for already running container:  
```
docker inspect blissull_hopper
>>> Config section
```
***
<a name="netw"></a>
Networking. Link containers  
```
docker run -d --name=clickcounter --link redis:redis -p 8085:5000 kodekloud/click-counter
```
The usual container IP is 172.17.0.X  
The usual docker DNS IP is 127.0.0.11  
`--network=host` will not require any mapping  
`docker network ls` show all networks  
***
<a name="compose"></a>
Docker-compose.yml example:  
[DOCS](https://docs.docker.com/compose/gettingstarted/)  
```yml
version: "3.9"
services:
  gamev1:
    image: "oborzykin/eloapp:gamev1"
    container_name: game
    ports:
      - "8080:8080"
  userv1:
    image: "oborzykin/eloapp:userv1"
    container_name: user
    ports:
      - "8090:8090"
```
From espocrm docs
```yml
# Use root/example as user/password credentials
version: '3.1'

services:

  db:
    image: mariadb
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example
    volumes:
      - "./.data/db:/var/lib/mysql"
  adminer:
    image: adminer
    restart: always
    ports:
      - 8080:8080
  web:
    image: kavatech/espocrm:5.7.11-2
    restart: always
    depends_on:
      - db
    volumes:
      - "./espocrm-data:/var/www/data"
    ports:
      - 8888:80
```