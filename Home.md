Welcome to the dockerFun wiki!

Dump:<br>
Difference between Docker and VMs:<br>
a. No layer of Hypervisor [https://en.wikipedia.org/wiki/Hypervisor], a layer between host kernel and individual kernels to communicate <br>
b. Docker containers are portable to any platform and take very less space<br>
c. 

Install Docker on Mac:<br>
- Download Docker Toolbox [Mac] from https://www.docker.com/products/docker-toolbox <br>
- Docker currently runs only Linux, for Mac Docker Toolbox do install virtual box [might need update] to run Boot2Docker <br>
- Run `docker-machine ls `<br>
This will return docker status along with virtualbox details<br>
- Run `docker info` to get docker details

Troubleshooting:<br>

- docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.<br>
Run `docker-machine status` <br>
if, Stopped. Then run docker-machine start <br>

