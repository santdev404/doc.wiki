# Docker laravel
## Docker build
```
docker build .
docker run –rm imageID
```

## Docker up & build all
```
docker-compose up --build
```

## Start container
```
docker-composer up
```

## Build docker
```
docker-compose build composer
```

## Run commads on composer
```
docker-compose run --rm composer create-project laravel/laravel .
```

------------------------------------------------

## Install npm
```
docker-compose run --rm npm install
```

## Compile assets
```
docker-compose run --rm npm run dev
```

------------------------------------------------
## Run artisan commads
```
docker-compose run --rm artisan migrate
```

------------------------------------------------


## seach ports
```
sudo lsof -i -P -n | grep LISTEN
```

## apache status /stop
```
sudo systemctl status apache2
sudo systemctl stop apache2
```
-------------------------------------------

##  To stop MySQL server use the following command:
```
sudo service mysql stop
```

##  To start MySQL server use the following command:
```
sudo service mysql start
```

##  To restart MySQL server use the following command:
```
sudo service mysql restart
```

##  To check MySQL server status (i.e. whether it is running or not) you can use the following command:
```
sudo service mysql status
```

##  Detiene y borra contenedores, redes e IMÁGENES asociadas
```
docker compose down --rmi all --volumes
```

##  Levanta todo limpio
```
docker compose up -d
```