Neeeded to install:

    apt-get install libmysqlclient-dev
    apt-get install mysql-client
    pip install mysql-python
    pip install uwsgi
    apt-get install nginx



##Steps
create network

    docker network create app

build flaskapp container

    docker build -t dnaranjo/flaskapp .

runmysql container

    docker run --name rutaaccesible_mysql --net=app -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.7

run flask container

    docker run --name rutaaccesible_flaskapp -p 80:80 -v /data:/data --net=app -d dnaranjo/flaskapp

install requirements

```
source /data/rutaaccesible_venv/bin/activate
pip install -r /data/rutaaccesible/requirements.txt
```


[Serving Flask with nginx](http://vladikk.com/2013/09/12/serving-flask-with-nginx-on-ubuntu/)


## Usefull commands
* Access a container's terminal

`docker exec -t -i container_name /bin/bash`

