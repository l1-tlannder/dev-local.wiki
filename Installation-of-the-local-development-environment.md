* Install [virtualbox](https://www.virtualbox.org/)
* Download Ubuntu LTS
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
## Install Zsh
```
apt-get -y install zsh git-core
```

## Install oh-my-zsh
```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

## Install powerlevel9k
```
git clone https://github.com/bhilburn/powerlevel9k.git ~/.oh-my-zsh/custom/themes/powerlevel9k
echo 'source  ~/.oh-my-zsh/custom/themes/powerlevel9k/powerlevel9k.zsh-theme' >> ~/.zshrc
```