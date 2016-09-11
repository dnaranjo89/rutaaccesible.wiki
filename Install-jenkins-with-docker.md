### Dockerfile
```
FROM jenkins
MAINTAINER james@example.com
ENV REFRESHED_AT 2016-06-01

USER root
RUN apt-get -qqy update && apt-get install -qqy sudo
RUN echo "jenkins ALL=NOPASSWD: ALL" >> /etc/sudoers
RUN wget http://get.docker.com/builds/Linux/x86_64/docker-latest.tgz
RUN tar -xvzf docker-latest.tgz
RUN mv docker/* /usr/bin/

USER jenkins
RUN /usr/local/bin/install-plugins.sh junit git git-client ssh-slaves greenballs chucknorris
```

### Intructions
```
# Build image
docker build -t dnaranjo/jenkins .

# Create jenkins_home dir and grant permissions
mkdir -p /var/jenkins_home
chown -R 1000 /var/jenkins_home

# Run container
docker run -d -p 8080:8080 -p 50000:50000 -v /var/jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock  --name jenkins dnaranjo/jenkins
```

Check the logs to get jenkins' password: `docker logs jenkins -f`