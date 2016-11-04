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

- Docker Hub: Its an online repository for saving images that can be share across and can be pull via `docker pull ` command like wise can be push via `docker push` command<br>
https://hub.docker.com/r/rajivbhati12/firstrepository/ <br>


Commands: <br>
- `eval "$(docker-machine env default)" `: Connect basic terminal to docker daemon for executing docker commands. You can also launch docker terminal via Docker Quick Start Terminal
- `docker ps -a`: display list of containers; `-a ` to include stopped containers<br>
- `docker images `: display list of images<br>
- `docker rmi $(docker images -q) `: remove all docker images<br> Note: images can't be remove before removing containers
- `docker rm $(docker ps -a -q) `: remove all docker containers<br>
- `docker run <image> `: Create new container and start image in that container; if image not found locally then will download it from hub to proceed
- `docker start <name|id> `: Start one or more stopped container
- `docker stop <name|id> `: Stop one or more running container
- `docker login `: To login to docker hub
- `docker logout `: To logout from docker hub
- `docker-machine ip `: Get ip address of machine where docker is running <default machine>
- `docker run -it --rm busybox echo "hello world" `: `--rm ` will auto delete created container once the container is not running, in this case once the print of hello world is done it will delete the container
- `docker ps -f "status=exited" `: Get list of all stopped container, `-f ` is to apply filter
- `docker restart $(docker ps -q -f "status=exited") `: Restart all stopped container
- `docker exec -it <container id/name> /bin/bash `: Access running container file system

Fun Part:<br>
Case 1: Start hello world web app in docker machine <br>
- Get connected to docker hub
- Run `tutum/hello-world ` container on port 8081. Command: `docker run --name fun_container -p 8081:80 tutum/hello-world `
- Launch browser type `<docker-machine ip>:8081 `

Explanation:<br>
- Connected to hub to get access to all available images<br>
- Pull image tutum/hello-world from hub, create new container, initialize container name as fun_container and to access web app outside docker daemon connect port 80 of docker daemon to local machine port 8081. Then Start the container<br>
- Access app<br>
- Once the container stop so do the web app

Case 2: Run Hello World on busybox <br>
- Get connected to docker hub
- Pull `busybox `. Command: `docker pull busybox`
- Execute: `docker run busybox /bin/echo 'hello world' `

Explanation:<br>
- Connected to hub to get access to all available images<br>
- Pull image busybox from hub. BusyBox combines tiny versions of many common UNIX utilities into a single small executable https://hub.docker.com/r/_/busybox/
- Run echo command in busybox<br>

case 3: Push docker image to hub<br>
- Get connected to hub<br>
- Do `commit` on target container <br>
- Run push command<br>

Explanation:<br>
- Connect to hub to enable authentication
- `docker commit <containerid> <userid/expect_image_name>`, this will create an image that can be push to hub <br>

Troubleshooting:<br>

- docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.<br>
Run `docker-machine status` <br>
if, Stopped. Then run docker-machine start <br>


 