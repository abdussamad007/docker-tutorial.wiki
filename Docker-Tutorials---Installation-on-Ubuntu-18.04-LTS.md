Welcome to the docker-tutorial wiki!
I already had docker installed in my Ubuntu 18.04 LTS. So I uninstalled it and reinstall.
To uninstall docker from the Linux Ubuntu 18.04 LTS , execute the following series of commands. Which remove or clean the dependencies which were copied during fresh installation.

**Uninstall Docker**

sudo apt-get purge -y docker.io 

sudo apt-get autoremove -y --purge docker.io

sudo apt-get autoclean

sudo rm -rf /var/lib/docker

sudo rm -rf /etc/docker

sudo rm /etc/apparmor.d/docker

sudo apt-get purge runc containerd docker.io

Or installing the newer version you can uninstall older version by the below commands

Older versions of Docker were called docker, docker.io , or docker-engine. If these are installed, uninstall them:

**$ sudo apt-get remove docker docker-engine docker.io containerd runc**

It’s OK if apt-get reports that none of these packages are installed.

The contents of /var/lib/docker/, including images, containers, volumes, and networks, are preserved. The Docker CE package is now called docker-ce.

**Supported storage drivers**

Docker CE on Ubuntu supports **overlay2** and **aufs** storage drivers.

For new installations on version 4 and higher of the Linux kernel, **overlay2** is supported and preferred over aufs. Docker CE uses the **overlay2** storage driver by default. If you need to use **aufs** instead, you need to configure it manually. See aufs

Now, follow the steps mentioned nicely in the docker user manual.
[Docker Installation in Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

At the end of the installation , you need to validate if docker is installed properly.

Verify that Docker CE is installed correctly by running the hello-world image.

**$ sudo docker run hello-world**

This command downloads a test image and runs it in a container. When the container runs, it prints an informational message and exits

However , you may get the below error

abdus@abdus-HP-EliteBook-8460p:~$ docker run hello-world

Unable to find image 'hello-world:latest' locally

latest: Pulling from library/hello-world

1b930d010525: Pulling fs layer 

docker: open /var/lib/docker/tmp/GetImageBlob769133861: no such file or directory.

See 'docker run --help'.

Now to check if any image is running or not  execute the following 

abdus@abdus-HP-EliteBook-8460p:~$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE

You see , nothing is running . To solve the above problem  run the below command

**abdus@abdus-HP-EliteBook-8460p:~$ systemctl restart docker**

Now check if hello-wworld is running or not.


abdus@abdus-HP-EliteBook-8460p:~$ docker run hello-world

Unable to find image 'hello-world:latest' locally

latest: Pulling from library/hello-world

1b930d010525: Pull complete 

Digest: sha256:2557e3c07ed1e38f26e389462d03ed943586f744621577a99efb77324b0fe535

Status: Downloaded newer image for hello-world:latest

Hello from Docker!

This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:

 1. The Docker client contacted the Docker daemon.

 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)

 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.

 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:

 $ docker run -it ubuntu bash


Share images, automate workflows, and more with a free Docker ID:

 https://hub.docker.com/

For more examples and ideas, visit:

 https://docs.docker.com/get-started/

abdus@abdus-HP-EliteBook-8460p:~$ docker image ls

REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE

hello-world         latest              fce289e99eb9        3 weeks ago         1.84kB


abdus@abdus-HP-EliteBook-8460p:~$ docker container ls --all

CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               
NAMES

a0f76fda0377        hello-world         "/hello"            13 minutes ago      Exited (0) 13 minutes ago                       

trusting_bhaskara


By these we successfully installed docker in Ubuntu 18.04 LTS





