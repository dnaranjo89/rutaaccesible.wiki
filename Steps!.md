```
# Clone repositories
git clone https://github.com/dnaranjo89/rutaaccesible_docker.git
git clone https://github.com/dnaranjo89/rutaaccesible.git

# Create virtual environment
virtualenv rutaaccesible_venv
source /data/rutaaccesible_venv/bin/activate
pip install -r /data/rutaaccesible/requirements.txt

# Create network
docker network create app

# Run containers
docker run --name rutaaccesible_mysql --net=app -e MYSQL_ROOT_PASSWORD=123456 -e MYSQL_DATABASE=rutaaccesible -d mysql:5.7
docker run --name rutaaccesible_flaskapp -p 80:80 -v /data:/data --net=app -d dnaranjo/flaskapp

# Create the tables in the database
docker exec -t -i rutaaccesible_flaskapp /bin/bash
source /data/rutaaccesible_venv/bin/activate
cd /data/rutaaccesible
python
 >> from web import db
 >> db.create_all()
```
