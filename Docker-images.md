# Images
 
## Create and tag image
```
docker build -t <image_name>:<image_tag_name> .
docker build -t apache-centos:primera .
```
## search image
```
docker images | grep apache-centos
```
 
## history
```
docker history -H apache-centos:latest
```
 
## Create container
```
docker run -d apache-centos
```
 
## Container with name
```
docker run -d --name <container_name> <image_name>:<image_tag_name>
 
docker run -d --name apache apache-centos
```
 
## Container with name and port "-p"
```
docker run -d --name apache -p 80:80 apache-centos:apache-cmd
```
 
## Delete container
```
docker rm -fv <container_name>
docker rm -fv apache
```

## Container logs
```
docker logs -f <container_name>
docker logs -f strange_mendel
```
 
## Generate ssl cert
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mysitename.key -out mysitename.crt
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout docker.key -out docker.crt
```
 
## Delete images
```
docker rmi <image_name>:<image_tag>
```
 
## Create custom dockerFile
```
docker build -t <image_name> -f <custom_dockerFile_name>
```
 
## Filter by danglinf images
```
docker images -f dangling=true
```
 
## Delete dangling images
```
docker images -f dangling=true -q | xargs docker rmi
```