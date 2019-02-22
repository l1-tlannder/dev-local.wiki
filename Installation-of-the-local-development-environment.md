# Overview
This repo is intended to create a complete DevOps tooling machine!

# What is included?
* [Ubuntu LTS](https://www.ubuntu.com/)
* Encrypted drive
* SSHFS
* Unattended OS upgrades
* [AWS CLI](https://aws.amazon.com/cli/)
* [Terraform](https://www.terraform.io/)
* [nvm](https://github.com/creationix/nvm)
* [Zsh](https://www.zsh.org/)
* [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)
* [powerlevel9k](https://github.com/bhilburn/powerlevel9k)
* [pip](https://pip.pypa.io/en/stable/)
* [pipenv](https://pipenv.readthedocs.io/en/latest/)
* [Docker](https://www.docker.com/)
* [Ansible](https://www.ansible.com/)
* [Go](https://golang.org/)
* Java
* Python

# Installation

* Install [virtualbox](https://www.virtualbox.org/)
* Download Ubuntu LTS ISO
* Update the hosts file
```
root@dev01:~# cat /etc/hostname
dev01
```
* Configure static IP
```
root@dev01:~# cat /etc/netplan/01-netcfg.yaml
# This file describes the network interfaces available on your system
# For more information, see netplan(5).
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: yes
    enp0s8:
      addresses: [192.168.56.10/24]
      dhcp4: no


root@dev01:~# cat /etc/hosts
127.0.0.1	localhost
192.168.56.10	dev01.loc dev01
```
## Configure security
upload your private key
```
mkdir ~/.ssh && chmod 0700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 0600 ~/.ssh/authorized_keys

root@dev01:~# cat .ssh/authorized_keys
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICwcbCH5ODGKcrarBuSlmuiejF9bTvZXQdl6tkNAoVJe tlannder@CAN-JLC-NPHV2R
```

## install basic tools
```
apt update && \
apt install -y tree
```

## Install Zsh
```
sudo apt-get update
sudo apt-get -y install zsh git-core curl fontconfig

chsh -s $(which zsh)

sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
git clone https://github.com/bhilburn/powerlevel9k.git ~/.oh-my-zsh/custom/themes/powerlevel9k
wget https://github.com/powerline/powerline/raw/develop/font/PowerlineSymbols.otf
wget https://github.com/powerline/powerline/raw/develop/font/10-powerline-symbols.conf
mkdir -pv ~/.local/share/fonts/
mv PowerlineSymbols.otf ~/.local/share/fonts/
mkdir -pv ~/.config/fontconfig/conf.d/
mv 10-powerline-symbols.conf ~/.config/fontconfig/conf.d/
fc-cache -vf ~/.local/share/fonts/
```

## Enable automatic updates
```
sudo apt install unattended-upgrades

# update your email
/etc/apt/apt.conf.d/50unattended-upgrades
...
Unattended-Upgrade::Mail "user@example.org";

# enable auto updates
cat /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";

# check the installation
sudo unattended-upgrades --dry-run --debug
```

## install pip
```
sudo apt install python3-pip
```
Make sure to add the pipenv executable to the path
```
~/.zshrc
export PATH=$HOME/bin:$HOME/.local/bin:/usr/local/bin:$PATH
```

## create Python development virtual environment and install some useful packages
```
cd $HOME && \
mkdir -p py3-venv-dev && \
cd py3-venv-dev && \
pipenv install awscli boto requests pybase64
```

## install nvm
```
cd $HOME && \
git clone https://github.com/lukechilds/zsh-nvm.git ~/.zsh-nvm
```

## Then source it in your .zshrc 
```
source ~/.zsh-nvm/zsh-nvm.plugin.zsh
```
## install go
```
cd $HOME && \
curl -O "https://dl.google.com/go/go1.11.5.linux-amd64.tar.gz" && \
mkdir -pv $HOME/go/{src,pkg,bin} && \
tar -C /usr/local -xzf go1.11.5.linux-amd64.tar.gz
```
* update PATH to include `$HOME:/go/bin:/usr/local/go/bin`

## installing Terraform
```
mkdir -p $HOME/downloads && \
cd $HOME/downloads && \
curl -O https://releases.hashicorp.com/terraform/0.11.11/terraform_0.11.11_linux_amd64.zip && \
apt install unzip && \
unzip downloads/terraform_0.11.11_linux_amd64.zip && \
mv terraform $HOME/.local/bin
```

## Docker CE
```
# Install packages to allow apt to use a repository over HTTPS
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

# Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Verify the GPG key
sudo apt-key fingerprint 0EBFCD88

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

# Install the latest version of Docker CE and containerd, or go to the next step to install a specific version 
sudo apt-get update \
sudo apt-get install docker-ce docker-ce-cli containerd.io

# verify installation
docker run hello-world
```

## install Java JDK
```
apt install openjdk-8-jdk
```

## install Maven
```
mkdir -p $HOME/downloads && \
cd $HOME/downloads && \
curl -O http://httpd-mirror.sergal.org/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.tar.gz && \
tar -C /usr/local -xzf apache-maven-3.6.0-bin.tar.gz
```
* update PATH to include `$HOME:/go/bin:/usr/local/apache-maven-3.6.0/bin`

# Post installation config
```
git config --global user.name "Your Name"
git config --global user.email johndoe@example.com
```

## SSHFS
install sshfs inside the VM
```
apt-get install sshfs
```

On your host (MAC) install FUSE and SSHFS [osxfuse.github.io](http://osxfuse.github.io/)
Mount your working directory for easy access
```
sudo mkdir /Volumes/dev01
sudo sshfs -o allow_other,defer_permissions,reconnect,fsname=dev01 dev01:/ /Volumes/dev01
```

# Ansible installation
```
mkdir -p $HOME/github.com/ansible && \
cd $HOME/github.com/ansible && \
git clone https://github.com/ansible/ansible.git --recursive && \
cd $HOME/github.com/ansible/ansible && \
git checkout -b stable-2.7
```