Pull container  
`docker pull nginx`  
Run container (will pull if not downloaded yet). -d for detached mode  
`docker run -d nginx`  
Pull all versions of image  
`docker pull -a ibmcom/guestbook`  
Run container in interactive mode (e.g ubuntu's bash console)  
`docker run -it ubuntu bin/bash`  
To stop container (by part of ID)  
`docker stop 34fdff`  
To remove container (with space divider can remove sevaral)  
`docker rm 34fdff a452aa 5acdfa`  
To remove image (by part of ID)  
`docker rmi ad4cfc`  
To execute command in running container (withou switching to it)  
`docker exec 4bed91bdf872 cat etc/hosts`  