1.) define base image install location from config /var/lib/spacecamp/$image_name
2.) install image ```debootstrap --arch=amd64 jessie $image_name```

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