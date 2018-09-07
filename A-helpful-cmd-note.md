# For note some helpful command
## to list all hard disk on system
`$ lsblk`

## to mount a hard disk to system

**format disk (optional ) : xvdb the disk want to format as ext4 **

`$ sudo mkfs -t ext4 /dev/xvdb`

## To mount hdd to system

`sudo mount /dev/xvdb ~/ext-disk-mount/`

## To stop all docker container

`docker stop $(docker ps -aq)`

## To Remove all containers

`docker rm $(docker ps -aq)`

## Remove all images

 `docker rmi $(docker images -q)`

