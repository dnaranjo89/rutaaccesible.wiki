Neeeded to install:

    apt-get install libmysqlclient-dev
    apt-get install mysql-client
    pip install mysql-python
    pip install uwsgi
    apt-get install nginx



##MySQL in docker
    docker run --name rutaaccesible_mysql -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.7
[Serving Flask with nginx](http://vladikk.com/2013/09/12/serving-flask-with-nginx-on-ubuntu/)


## Usefull commands
* Access a container's terminal

`docker exec -t -i container_name /bin/bash`

