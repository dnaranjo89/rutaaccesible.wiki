Neeeded to install:

    apt-get install libmysqlclient-dev
    apt-get install mysql-client
    pip install mysql-python
    pip install uwsgi
    apt-get install nginx


[Serving Flask with nginx](http://vladikk.com/2013/09/12/serving-flask-with-nginx-on-ubuntu/)



## Nginx conf
```
server {
    listen      80;
    server_name localhost;
    charset     utf-8;
    client_max_body_size 75M;

    location / { try_files $uri @yourapplication; }
    location @yourapplication {
        include uwsgi_params;
        uwsgi_pass unix:/data/rutaaccesible_uwsgi.sock;
    }
}

```

## uWSGI conf
```
[uwsgi]
#application's base folder
base = /data

#python module to import
app = run
module = %(app)

home = %(base)/rutaaccesible_env
pythonpath = %(base)/rutaaccesible

#socket file's location
socket = %(base)/%n.sock

#permissions for the socket file
chmod-socket    = 666

#the variable that holds a flask application inside the module imported at line #6
callable = webapp

#location of log files
logto = /var/log/uwsgi/%n.log

#tell uWSGI to rewrite PATH_INFO and SCRIPT_NAME according to mount-points
manage-script-name = true

```
