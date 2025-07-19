1) Start ubuntu server VPS  
2) Initial preparation of server:   
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04  
`create user jenkins with sudo access, enable firewall, allow ssh access only with key   `
3) Install Java:  
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04-ru
4) Install Jenkins:  
https://pkg.jenkins.io/debian/
5) Follow this guide: `https://www.youtube.com/watch?v=djHcOF9SKjs`  
  
a. Setup our hostname provider so you can access Jenkins by domain name with port :8080, e.g:  
`http://obdev.work:8080/`  
b. install nginx:  
`sudo apt install nginx-full`  
`cd /etc/nginx/sites-available/`  
`sudo touch obdev.work`  
`sudo nano obdev.work`  
Insert the configuration:  
```
server {
		server_name obdev.work;

    location / {
		proxy_set_header HOST $host:$server_port;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;

		proxy_pass http://127.0.0.1:8080;
    }
}
```
`cd ../sites-enabled/`  
`sudo ln -s ../sites-available/obdev.work`  
  
Open 80 port in Firewall:  
`sudo ufw allow 80`  
`sudo systemctl restart nginx`  
  
Now our website can be accessed without port:  
http://www.obdev.work/

c. Setup jenkins to allow 8080 access only for localhost 127.0.0.1  
```
cd /etc/default
sudo nano jenkins
add HTTP_HOST=127.0.0.1
add to Jenkins Args --httpListenAddress=$HTTP_HOST
restart jenkins и nginx
```  
  
d. Install certbot for https
https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/  
`sudo certbot certonly --nginx`  
`sudo certbot install --nginx`  
  
e. Restart nginx and jenkins if needed. Allow 443 port from firewall, try to access via https://www.obdev.work/  



ALT: can use proxy manager: https://www.youtube.com/watch?v=qlcVx-k-02E