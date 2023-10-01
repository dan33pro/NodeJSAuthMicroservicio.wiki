# Base de datos real: MySql

## Requisitos previos

1. **Tener instalado previamente Docker:** Desde el siguiente enlace puedes encontrar las instrucciones sobre como realizar la instalacion en la version de tu sistema operativo: [docker guide](https://docs.docker.com/engine/install/)

2. Descargar previamente la imagen de MySQL desde los repositorios de DockerHub. Esto lo puedes hacer ejecutando el siguiente comando:
`docker pull mysql:latest`. Esto descargará una imagen del contenedor de MySQL con el tag latest

3. Crear una red dentro Docker para que los distintos contenedores se comuniquen entre sí, se puede crear con la siguiente línea de comando:
`docker network create apptransmosquera`

## Sin manifiesto con Docker

Esta es la manera más sencilla de crearlo, se crea a demanda con la siguiente línea de comando como ejemplo:
```bash
# Create dir for database data  
mkdir -p /opt/mysql
 
# Create MySQL container 
docker run -d \
    --name apptransmosquera-mysql \
    --network apptransmosquera\
    -e MYSQL_ROOT_PASSWORD="RandomPassword" \
    -v /opt/mysql:/var/lib/mysql \
    -p 3306:3306 \
    mysql:latest
```

## Con Manifestó con Docker

Él manifestó es un archivo con formato .yml que mediante un comando ejecutado en la terminal permite crear un contenedor con los parámetros que establezcamos dentro del archivo .yml.

1. **Crear un volumen independiente para hacer la información persistente:** Esto es común de utilizar para guardar la información fuera del contenedor, para cuando este se detiene al crear otro contenedor con los parámetros que le indiquen que utilice este volumen, el contenedor que se cree siempre utilizara la misma información, para ello utilizaremos el siguiente comando: `docker volume create apptransmosquera-mysql-data`

2. **Archivo YAML:** Nuestro archivo `docker-compose.yml` podría tener la forma:
```yml
version: '3'

networks:
  default:
    external:
      name: apptransmosquera

volumes:
 apptransmosquera-mysql-data:
   external: true

services:

  mysql:
    image: mysql:latest
    ports:
      - 3306:3306
    volumes:
      - "./apptransmosquera-mysql/mysql:/etc/mysql/mysql.conf.d"
      - "apptransmosquera-mysql-data:/var/lib/mysql"
      - "./apptransmosquera-mysql/scripts:/tmp/scripts"
    environment:
      - MYSQL_HOST=${MYSQL_HOST}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_PORT=${MYSQL_PORT}
```
> No olviden definir las variables de entorno

3. Para iniciar el contenedor basta con correr `docker-compose up -d`

## Complementa con PHPMyAdmin

PHPMyAdmin es una herramienta web que permite manejar nuestra base de datos, es de fácil uso, podrías incluirla con el siguiente archivo .yml:
```yml
version: '3'

networks:
  default:
    external:
      name: apptransmosquera

volumes:
 apptransmosquera-mysql-data:
   external: true

services:

  mysql:
    image: mysql:latest
    container_name: db
    ports:
      - 3306:3306
    volumes:
      - "./apptransmosquera-mysql/mysql:/etc/mysql/mysql.conf.d"
      - "apptransmosquera-mysql-data:/var/lib/mysql"
      - "./apptransmosquera-mysql/scripts:/tmp/scripts"
    environment:
      - MYSQL_HOST=${MYSQL_HOST}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_PORT=${MYSQL_PORT}
  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: pma
    links:
      - mysql
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
      PMA_ARBITRARY: 1
      UPLOAD_LIMIT: 300M
    restart: always
    ports:
      - 8081:80
```

O con un contenedor a demanda:
```bash
docker run -d \
    --name apptransmosquera-phpmyadmin \
    --network apptransmosquera\
    -e PMA_HOST=apptransmosquera-mysql \
    -p 8080:80 \
    phpmyadmin/phpmyadmin:latest
```

> No olvides descargar la imagen de phpmyadmin con `docker pull phpmyadmin/phpmyadmin:latest`

### Consejos

1. Para ingresar al motor de base de datos desde la bash puedes usar el siguiente comando: `mysql -h 127.0.0.1 -u root -pPASS`
2. Para ingresar a phpmyadmin, con el campo servidor vacío, el usuario root y la contraseña del root de mysql:
![image](https://github.com/dan33pro/NodeJSAuthMicroservicio/assets/52634579/d83c80e1-a33a-48d1-a4c1-f9f5f6e3ab92)

> Funete [MySQL en Docker](https://essentecla.com/tutorial-mysql-docker/#:~:text=El%20c%C3%B3digo%20anterior%20debe%20guardarse%20como%20un%20archivo,linea%20de%20ejemplo%3A%20docker-compose%20-f%20mysql-stack.yml%20up%20-d)

Más información al respecto en [Como crear un contenedor con Docker-Mysql y persistir la información](https://platzi.com/tutoriales/1432-docker-2018/3268-como-crear-un-contenedor-con-docker-mysql-y-persistir-la-informacion/)
