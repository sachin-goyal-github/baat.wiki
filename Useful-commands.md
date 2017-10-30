* Remove all images and containers:
    - `docker stop $(docker ps -a -q) && docker rm $(docker ps -a -q) && docker rmi $(docker images -q)`

* Build image:
    - `docker build -t baat .`

* Run container in background:
    - `docker run -P -d --name baat --link rabbitmq -t baat`

* Run container in interactive mode:
    - `docker run -P -i --name baat --link rabbitmq -t baat`

* Build and just recreate a particular service (with docker compose):
```
mvn clean package
export SERVICE=baat-web
docker stop baat_${SERVICE}_1
docker rm baat_${SERVICE}_1
docker rmi sachingoyaldocker/${SERVICE}
docker-compose up &
```
