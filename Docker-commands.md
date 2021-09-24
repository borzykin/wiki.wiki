Pull container  
`docker pull nginx`  
Run container (will pull if not downloaded yet). -d for detached mode  
`docker run -d nginx`  
Pull all versions of image  
`docker pull -a ibmcom/guestbook`  
**Run container in interactive mode** (e.g ubuntu's bash console)  
`docker run -it ubuntu bin/bash`  
To **execute command in running container** (withou switching to it)  
`docker exec 4bed91bdf872 cat etc/hosts`  
  
**Port mapping** -> app's 5000 port to 80 of host:  
`docker run -p 80:5000 mywebapp/container`  
**Volume mapping** (map dir on docker host to dir inside container):    
`docker run -v /opt/data:/var/lib/mysql mysql`
  
To stop container (by part of ID)  
`docker stop 34fdff`  
To remove container (with space divider can remove sevaral)  
`docker rm 34fdff a452aa 5acdfa`  
To remove image (by part of ID)  
`docker rmi ad4cfc`  
Info about container:  
`docker inspect blissull_hopper`  
Get container logs:  
`docker logs blissull_hopper`    