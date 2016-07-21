Welcome to the dockerFun wiki!


Difference between Docker and VMs:<br>
a. No layer of Hypervisor [https://en.wikipedia.org/wiki/Hypervisor], a layer between host kernel and individual kernels to communicate <br>
b. Docker containers are portable to any platform and take very less space<br>

Install Docker on Mac:
- Download Docker Toolbox [Mac] from https://www.docker.com/products/docker-toolbox <br>
- Docker currently runs only Linux, for Mac Docker Toolbox do install virtual box [might need update] to run Boot2Docker <br>
- Run `docker-machine ls `<br>
This will return docker status along with virtualbox details<br>
- Run `docker info` to get docker details

Components:
- Images: An image is a filesystem and parameters to use at runtime. It doesn’t have state and never changes<br>
https://docs.docker.com/v1.5/articles/baseimages/ <br>

- Container: A container is a running instance of an image<br>

- Docker Hub: Its an online repository for saving images that can be share across and can be pull via `docker pull ` command <br>
https://hub.docker.com/r/rajivbhati12/firstrepository/ <br>

Commands: <br>
- `docker ps -a`: display list of containers; `-a ` to include stopped containers<br>
- `docker image `: display list of images<br>
- `docker rmi $(docker image -q) `: remove all docker images<br>
- `docker rm $(docker ps -a -q) `: remove all docker containers<br>
- `docker run <image> `: Create new container and start image in that container; if image not found locally then will download it from hub to proceed
- `docker start <name|id> `: Start one or more stopped container
- `docker stop <name|id> `: Stop one or more running container
- `docker login `: To login to docker hub
- `docker logout `: To logout from docker hub
- `docker-machine ip `: Get ip address of machine where docker is running <default machine>



Troubleshooting:<br>

- docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.<br>
Run `docker-machine status` <br>
if, Stopped. Then run docker-machine start <br>
 