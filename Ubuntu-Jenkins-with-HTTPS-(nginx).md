1) Start ubuntu serve VPS  
2) Initial preparation of server:   
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04  
create user with sudo access, enable firewall, allow ssh access only with key   
3) Install Java:  
https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04-ru
4) Install Jenkins:  
https://pkg.jenkins.io/debian/
5) Follow steps:  
a. Setup our hostname provider so you can access Jenkins by domain name with port :8080, e.g:  
`http://obdev.work:8080/`  
b. install nginx:  
`sudo apt install nginx-full`  
`cd /etc/nginx/sites-available/`  
`sudo touch obdev.work`  
`sudo nano obdev.work`  
вставить конфигурацию:  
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
  
После этого важно не забыть открыть доступ к 80 порту в Firewall:  
`sudo ufw allow 80`  
`sudo systemctl restart nginx`  
  
Теперь при переходе по нашему домену - нас должно пустить без порта, пример:  
http://www.obdev.work/

c. установить 8080 порт только для 127.0.0.1  
```
cd /etc/default
sudo nano jenkins
добавить HTTP_HOST=127.0.0.1
добавить в Jenkins Args --httpListenAddress=$HTTP_HOST
рестарт jenkins и nginx
```  
  
d. Certbot  
https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/  
`sudo certbot certonly --nginx`  
`sudo certbot install --nginx`  