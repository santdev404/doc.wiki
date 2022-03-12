
## Run docker
```
docker-compose up --build
docker-compose rm -f
docker-compose build
docker-compose up
docker-compose down
```
 
## Docker commit
```
docker commit <Container Id>
```
 
## Tag docker image
```
docker image tag <Image ID> docker_image_name
```
 
## List last 10 images
```
docker images ls | head
```
 
## Build docker
```
docker build -t docker_name .
docker build -t mydocker:1.2 .
```
 
## Run docker
```
docker run docker_name
docker run mydocker:1.1 figlet Hola
```
 
## Command history
```
docker image history <image id>
docker image history d3f4398b10d0
```

## Run container
```
docker run -d nginx:1.15.7
```
 
## Execute in current container
```
docker exec -it 4420ea43e942 bash
```
 
## Add local file inside docker container
```
docker run -v ~/ubuntu/index.html:/usr/share/nginx/html/index.html:ro -d nginx:1.15.7
docker run -v ~/index.html:/usr/share/nginx/html/index.html:ro -d nginx:1.15.7
docker run -v /home/adminuser/Docker/projects/ubuntu/index.html:/usr/share/nginx/html/index.html:ro -d nginx:1.15.7
```
 
## Expond a port from the container to the host `-p`
```
docker run -v /home/adminuser/Docker/projects/ubuntu/index.html:/usr/share/nginx/html/index.html:ro -p 8080:80 -d nginx:1.15.7
```