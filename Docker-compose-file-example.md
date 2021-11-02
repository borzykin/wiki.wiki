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