# Basic Docker exercises
Here are some examples to get you started with Docker basics.

You will need:
* Machine with Docker CE 
* Docker hub account https://hub.docker.com/signup

## Running a container
Use the following commands to run a base Debian container.
```
sudo docker run -it debian:latest bash
```

Now you should get a bash shell that is running inside the Debian base container.
Explore around using the following commands and compare the output when running the same commands on the main VM vs the container.
```
# check the linux kernel verison 
uname -a

# check the user 
id

# check the debian version
cat /etc/debian_version

# look at the running process
top

# oops, something is missing
# install top command
apt update; apt install procps -y

# look at the running process
top

ps -fea

# check the network interfaces
ip a s

# check the mounted file systems
df -h

# check the disks
lsblk

# check cpu and memory info
lscpu
free -h

# exit the container
exit
```

## Creating a custom container image
Lets use a docker file to create a custom container image.
```
# create a new set of directories to host your dockerfile
mkdir -p ~/docker/debian-custom1
cd ~/docker/debian-custom1

# get the sample Dockerfile and modify it to include the procps package
wget https://raw.githubusercontent.com/sturrent/kvm-build-with-cloud-image/master/misc/sample-Dockerfile -O Dockerfile

# use vi text editor to mace the fille looks like this
FROM debian:stable

RUN apt-get update && apt-get install -y openssh-client dnsutils curl procps

CMD ["/bin/bash"]

# build the new image
sudo docker build -t debian:custom1 .

# list existing docker images 
sudo docker images

# run a container with the new custom1 image
sudo docker run -it debian:custom1

# run top command and exit
top
exit
```

## Pushing images to docker hub
Now let's login to our personal docker hub account and push our custom image.
```
# login to your docker hub account
sudo docker login

# tag the custom1 image with your docker user
sudo docker tag debian:custom1 <DOCKER_USER>/debian:custom1

# push the image to your image repo
sudo docker push sturrent/debian:custom1

# check your images and tags at https://hub.docker.com/

```