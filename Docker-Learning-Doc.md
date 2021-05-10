# Introduction
 Docker is a open source tool, which is used to package code and dependecies into buildable unit, so that it can be deployed easy, and can be resused.

## What is image?
 Image is readonly template full of instruction which is used to create container.

## What is container?
  Container is runnable instance of an image.Container will run inside our computer, It wil have memory and own networking.It will have resources seperate from operating system.


When we run docker version on terminal it wil list two things,that is Docker client and Docker server.

### Docker Server or Docker Daemon
 This will create image and running container, it will take care of background processing

### Docker CLI
 command line tool we can interact with docker server or daemon

### Docker Default Comments

`docker container run hello-world`

container- docker context

busybox image is kind of unix server to download

`docker container run busybox`


`docker container ls`

It will show all the running container.

`docker container ls -a`

It will show all created container as well.


`docker container create hello-world`

create it will create runnable container from mentioned image 

`docker container start <container id>`

it will start the container but will not print anything on screen

To print and see the changes on the terminal we need to add -a flag (attach)

`docker container start -a <container-id>`


To clean up all the container

`docker system prune --all`
  --all all unused dangling image

`docker container logs id`
it will show errors, logs information

`docker container stop container id`

It will stop the running container.It will wait some seconds then only it will run kill command behind the scene

`docker container kill container id`

It will shutdown immediatley without waiting.

`docker container rm <container id>`

It will remove the container

If we want to force to remove container

`docker container rm -f <container id>`

To view detailed information about containerr

`docker container inspect <container id>`

Running command on already running container

`docker container exec -it <container id>`

 exec allows us to run command inside alreay running container
 it- interact with terminal
 sh-


