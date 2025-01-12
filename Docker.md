# Docker
## _Docker installation_

## Initial setup
```sh
sudo apt-get update
sudo apt-get install curl
```

## Get binary & execute
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

## Add permission
```sh
sudo usermod -aG docker adminuser
```

> `Force permissions just in case`
```sh
sudo chmod 666 /var/run/docker.sock
```

## Validate installation after restart session
```sh
docker info
```
## Add permission
- Install docker compose
Select last  release  `https://github.com/docker/compose/releases`
```sh
curl -L https://github.com/docker/compose/releases/download/1.29.2/docker-compose-Linux-x86_64 -o /tmp/docker-compose
```
 
## Edit permission
```sh
chmod +x docker-compose
```
 
## Move
```sh
sudo mv /tmp/docker-compose /usr/local/bin/docker-compose
```
 
## Test
```sh
docker-compose --vesion
which docker-compose
```

# Docker hello world
### Docker hello world
```
docker run --rm busybox:latest /bin/echo "hello there!!"
```
```
docker --help
docker run
```
##  List downloaded docker images
```
docker images
```
##  Shows runing docker images
```
docker ps -a
```
 
##  Stop docker image with the first 4 id digits
```
docker rm ####
```

## Show inside image
```
docker run -it --rm busybox:latest
```
 
## Remove the busybox image
```
docker rmi <image id from running the above command>
```

## Stop container, to stop a container with the ID "7f709c367949" after docker ps:
```
docker stop 7f709c367949
```