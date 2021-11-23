The goal here is to dockeriez each part of the application.
The application is split in five parts : database + mail + etherpad + quarkus + front.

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

### 2- Front : front.

A) Generate artefacts
```bash
cd front
docker-compose up --build
npx ng build
```

B) Run frontend
```bash
cd front
docker build -t doodle/front .
docker run -it -p 80:80 --network=api_intranet doodle/front
```

## Second level : All application runnable from one docker-compose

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