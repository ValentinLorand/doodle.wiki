The goal here is to dockerize each part of the application.
The application is split in five images : database + mail + etherpad + quarkus + nginx.

Having a dockerize application is nowadays a standard. Docker gives us the possibility to control more finely the environment in which the application runs. Ports control, libraries installed. Be able to deploy our application in containers is an important step in a DevOps approch.

One of the good security practises is to build our images from scratch as possible. So we decided to build our two personnal images from **alpine** image which is a basic docker image (5MB). Then, we install the required libraries for the proper functioning of the application.

Here an example of Dockerfile which build the front image with these securty concerns : 
```dockerfile
FROM alpine:latest

RUN apk update && apk add nginx

COPY ./dist/tlcfront /front
COPY ./nginx.conf /etc/nginx/http.d/default.conf

WORKDIR /front
EXPOSE 80

CMD echo "Démarrage du serveur NGINX sur le port 80..." && nginx -g "daemon off;"
```
We can see that we update the system and install nginx application.


## First level : Dockerization in 2 parts 

### 1- API : database + mail + etherpad + quarkus

A) Generate artefacts
```bash
cd api
./mvnw package -DskipTests
```

B) Run backend
```bash
docker-compose -f ./docker-compose.prod.yaml up --build
```

### 2- Front : nginx.

A) Generate artefacts
```bash
cd front
npm install
npm run build
```

B) Run frontend
```bash
cd front
docker build -t doodle/front .
docker run -it -p 80:80 --network=api_intranet doodle/front
```

## Second level : All applications runnable from one docker-compose

To gain time in building app, it's a good practise to gives to the devs to launch all the applications with the 5 containers in less command as possible. 

A) Generate artefacts
```
./generate_artefacts.sh
```

B) Run application
```
docker-compose.yml up --build
```

C) Test application

Go to [http://localhost/](http://localhost/) to test the good functionment