## List Docker CLI commands

docker

docker container --help

**## Display Docker version and info**

docker --version

docker version

docker info

**## Execute Docker image**

docker run hello-world

**## List Docker images**

docker image ls

**## List Docker containers (running, all, all in quiet mode)**

docker container ls

docker container ls --all

docker container ls -aq

## List stacks or apps

docker stack ls                                            

## Run the specified Compose file

docker stack deploy -c <composefile> <appname>  

## List running services associated with an app

docker service ls                 

## List tasks associated with an app

docker service ps <service>                  

## Inspect task or container

docker inspect <task or container>                   

## List container IDs

docker container ls -q                                      

## Tear down an application

docker stack rm <appname>                             

## Take down a single node swarm from the manager

docker swarm leave --force      
