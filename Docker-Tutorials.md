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