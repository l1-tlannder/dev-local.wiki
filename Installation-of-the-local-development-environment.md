* Install [virtualbox](https://www.virtualbox.org/)
* Download Ubuntu LTS
* Update the hosts file
```
root@dev01:~# cat /etc/hostname
dev01
```
* Configure static IP
```
root@dev01:~# cat /etc/hosts
127.0.0.1	localhost
192.168.56.10	dev01.loc dev01
```