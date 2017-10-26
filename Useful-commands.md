docker stop $(docker ps -a -q) && docker rm $(docker ps -a -q) && docker rmi $(docker images -q)```

docker build -t baat .

docker run -P -d --name baat --link rabbitmq -t baat

docker run -P -i --name baat --link rabbitmq -t baat

