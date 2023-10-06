# Base de datos real: MySql - docker-compose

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

# Base de datos real: MySql - Docker y Azure

1. Generar una máquina virtual Linux con las especificaciones que desees, (En este caso lo haremos sobre la capa gratuita del servicio - B1s).
2. Instalar Docker en la máquina virtual, tienes que conectarte por `ssh` ejemplo `sudo ssh -i ~/.ssh/your_key.pem nameUser@ipServer` esto si generaste el par clave de llaves para conectarte al servidor.
 
## Instalar usando el repositorio Apt

Antes de instalar Docker Engine por primera vez en un nuevo equipo host, necesita configurar el repositorio Docker. Después, puede instalar y actualizar Docker desde el repositorio.

1. Configure el repositorio Apt de Docker.
```bash
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
> Add Docker's official GPG key
```bash
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
> Add the repository to Apt sources
2. Instale los paquetes de Docker.
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
3. Compruebe que la instalación de Docker Engine se ha realizado correctamente ejecutando la imagen.`hello-world`
```bash
sudo docker run hello-world
```
Este comando descarga una imagen de prueba y la ejecuta en un contenedor. Cuando el contenedor se ejecuta, imprime un mensaje de confirmación y sale.
 Fuente [Docker Docs](https://docs.docker.com/engine/install/ubuntu/)

3. Levantar el contenedor de la Base de datos, para esto corremos:
```bash
sudo docker run --name container-name-mysql -e MYSQL_ROOT_PASSWORD=TuContraseña -e MYSQL_USER=tuUsuario -e MYSQL_PASSWORD=tuContraseñaDeUsuario -e MYSQL_DATABASE=nombreBD -p 3306:3306 -d mysql
```
> El usuario y las contraseñas son para el contenedor, y son independientes de la maquina virtual.

4. Cada vez que enciendas la máquina necesitas lanzar el contenedor con:
```bash
sudo docker container start /container-MSAuthDB-mysql
```

5. Añade una regla de Red para exponer el puerto 3306 en una Red Virtual o a un ip conocida, esto varía según tus necesidades, lo puedes hacer desde Azure Platform.

### Imagenes y contenedores Docker

1. Cuando levantemos cada microservico debemos tener en cuenta crear su `Dockerfile` que sera la base para ajustar el contenedor con dependecias, copiara el proyecto al contenedor y iniciara el contenedor, un ejemplo de este archivo sería:
```Dockerfile
FROM node:16.20.2

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
CMD ["npm", "start"]
```

En este caso se parte desde una imagen de node para configurar el contenedor.

2. También agregar el `.dockerignore` con la carpeta `node_modules` ya que esta se iniciara cuando se corra `npm install`
3. Luego construimos la imagen a partir del `Dockerfile` y ya con la imagen podemos levantar el contenedor, más detalle en la siguiente sección.

### Notas de Docker

1. Con `sudo docker ps` listamos los contenedores activos
2. Con `sudo docker ps -a` listamos los contenedores independientemente de su estado
3. Con `sudo docker images` listamos las imagenes disponibles en nuestro entorno para la construcción de contenedores
4. Con `sudo docker rmi id-imagen` borramos una imagen, siempre y cuando no la este usando ningun contenedor
5. Con `sudo docker rm [id_del_contenedor o nombre_del_contenedor]` borramos un contenedor
6. Con `sudo docker conatiner [start o stop] /[nombre_del_contenedor]` podemos iniciar o detener los contenedores
7. Si tenemos imagenes podemos crear contenedores poartiendo de estas imagenes, con la estructura `sudo docker run --name tu-container-name -e ATRIBUTO_1=TuValor -e ATRIBUTO_2=TuOtroValor -p 4300:3300 -d nombre_de_la_imagen_base:flag`

> Los atributos dependeran del tipo de imagen que estes usando en el contenedor, puedes encontrar la lista de atributos disponibles en `docker hub` buscando por el nombre la imagen, y te ayuadaran a configurar tus contenedores, son opcionales.
> El flag `-p` se usa para asiganar `puertoVisible:puertoInterno` que nos servira para exponer nuestros contenedores
> El flag `-d` permite mandar la ejecuación del contenedor a segundo plano, `flag` es opcional pero nos permite levantar nuestros contenedores a partir de las distintas versiones de las imagenes, esta información es visible en  `docker hub`.

8. Para bajar imagenes de `docker hub` corremos `sudo docker pull nombreImagen`, documentación detallada en `docker hub`
9. Para construir imagenes a partir de un `Dockerfile` corremos `sudo docker build -t nombre-para-tu-imagen .`
> El `.` hace referencia a la ruta del `Dockerfile`
10. Tambien puedes detener o iniciar contenedores con `sudo docker [stop o start] [id_del_contenedor]`

## Conexión desde DBeaver

1. Creas una nueva conexión, agregas la en server host la ip de la máquina, el nombre de la base de datos, el usuario y su password.
2. En Driver properties en la sección de Propiedad del usuario, agregamos dos propiedades `connectTimeout` defaul 20000 y `allowPublicKeyRetrieval` en true.
> Fuente [stackoverfloow](https://stackoverflow.com/questions/61749304/connection-between-dbeaver-mysql)
3. Prueba la conexión, en algunos casos puedes también usar un túnel ssh para acceder al puerto, dependerá de tus necesidades.
4. Ejecuta el Script que crea las tablas, las relaciones, y carga la información por default.

## API Cliente mysql

1. Para esto vamos a crear un archivo `mysql.js` en `/store` con:
```js
const mysql = require('mysql2');

const config = require('../config');

const dbconf = {
    host: config.mysql.host,
    user: config.mysql.user,
    password: config.mysql.password,
    database: config.mysql.database,
};


// Connect!
let connection;

function handleCon() {
    connection = mysql.createConnection(dbconf);
    connection.connect((err) => {
        if(err) {
            console.error('[db err]', err);
            setTimeout(handleCon, 2000);
        } else {
            console.log('DB Connected!');
        }
    });

    connection.on('error', err => {
        console.error('[db err]', err);
        if (err.code === 'PROTOCOL_CONNECTION_LOST') {
            handleCon();
        } else {
            throw err;
        }
    });
}

handleCon();

function list(table) {
    return new Promise((resolve, reject) => {
        connection.query(`SELECT * FROM Usuarios`, (err, data) => {
            if(err) return reject(err);
            resolve(err);
        });
    })
}

module.exports = {
    list,
};
```
> No olvides correr `npm i mysql2`

Donde iremos agregando más métodos para exportar
2. En nuestro archivo `config.js` lo ajustaremos así:
```js
require('dotenv').config();

module.exports = {
    api: {
        port: process.env.API_PORT || 3000,
    },
    jwt: {
        secret: process.env.JWT_SECRET || 'notasecret!',
    },
    mysql: {
        host: process.env.MYSQL_HOST || '',
        user: process.env.MYSQL_USER || '',
        password: process.env.MYSQL_PASSWORD || '',
        database: process.env.MYSQL_DB || '',
        port: process.env.MYSQL_PORT || '',
    }
};
```
> No olvides correr `npm i dotenv`

3. Actualiza tus variables de entorno en el `.env`
4. En el directorio `api/components` dentro de `auth` y `user` vamos a cambiar los dos `index.js` por:
```js
const ctrl = require('./controller');
const store = require('../../../store/mysql');

module.exports = ctrl(store);
```
5. Dentro de los `controller.js` en los mismos directorios no olvides cambiar:
```js
if (!store) {
    store = require('../../../store/dummy');
}
```
por:
```js
if (!store) {
    store = require('../../../store/mysql');
}
```
6. Realiza los ajustes en tus `controller.js` y agrega los metodos faltantes en `mysql.js` para que cumpla las mismas funciones que `dummy.js`