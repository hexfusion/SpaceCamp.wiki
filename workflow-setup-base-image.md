* define base image install location from config /var/lib/spacecamp/$image_name
* install image ```debootstrap --arch=amd64 testing $image_name``` * we need testing for nss-mymachines 

```
# inside base container
apt-get install vim dbus ssh openssh-server systemd systemd-container
systemctl enable systemd-networkd
systemctl enable ssh.service


ln -sf /dev/null /lib/systemd/network/80-container-host0.network
```

```
# set root password
sudo systemd-nspawn -D /var/lib/spacecamp/$image_name
#$ passwd
```

# in overlay
3.) install additional user
``` 
# define user data

$username = sam
$uid = id $username -u 
$god = id $username -g

# in container
adduser –uid $uid -gid $gid $username

# from host
ssh-copy-id $username $container_ip