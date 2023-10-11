# Microservicios: pros y contras

Los microservicios son una arquitectura de software que consiste en desarrollar una aplicación como un conjunto de servicios pequeños e independientes, cada uno ejecutando una única función específica. Estos servicios se comunican entre sí a través de protocolos ligeros como HTTP o gRPC. Aquí te presento los pros y contras de esta arquitectura:

## Pros de los Microservicios:

1. **Escalabilidad y Despliegue Independiente:** Los microservicios permiten escalar y desplegar componentes de forma independiente. Esto significa que puedes asignar más recursos a servicios específicos que requieran mayor capacidad sin afectar al resto de la aplicación.
2. **Desarrollo Ágil y Rápido:** Al ser pequeños y específicos, los equipos pueden trabajar de forma independiente en cada microservicio, acelerando el desarrollo y despliegue de nuevas características.
3. **Flexibilidad Tecnológica:** Cada microservicio puede estar desarrollado en un lenguaje y tecnología diferente, lo que permite utilizar la herramienta adecuada para cada componente.
4. **Facilita la Escalabilidad Horizontal:** Puedes replicar instancias de un microservicio según sea necesario, lo que facilita la gestión del tráfico y la escalabilidad horizontal.
5. **Facilita la Mantenibilidad:** Al ser unidades pequeñas y bien definidas, es más fácil realizar actualizaciones y correcciones sin afectar a otras partes del sistema.
6. **Mejora de la Resiliencia:** Un fallo en un microservicio no necesariamente afectará a otros servicios. La aplicación puede ser más robusta en presencia de fallos parciales.

## Contras de los Microservicios:

1. **Complejidad en la Orquestación:** La administración y coordinación de los microservicios puede ser compleja, especialmente en aplicaciones grandes con muchos servicios interconectados.
2. **Comunicación entre Servicios:** La comunicación entre microservicios a través de la red puede ser un punto de falla y requiere una gestión cuidadosa para evitar cuellos de botella o tiempos de espera.
3. **Consistencia de Datos:** Mantener la consistencia de los datos entre microservicios puede ser un desafío, especialmente en sistemas distribuidos.
4. **Descubrimiento y Registro de Servicios:** Necesitas una forma de descubrir y registrar los servicios disponibles para que puedan comunicarse entre sí.
5. **Costos de Operación:** La administración de una arquitectura de microservicios puede aumentar la complejidad y los costos operativos en comparación con una aplicación monolítica.
6. **Dificultades en la Transición:** La transición de una arquitectura monolítica a microservicios puede ser un proceso complejo y requiere una planificación cuidadosa.

En resumen, los microservicios ofrecen ventajas significativas en términos de agilidad, escalabilidad y flexibilidad tecnológica, pero también introducen desafíos en términos de complejidad de gestión y coordinación. La decisión de adoptar esta arquitectura debe considerar cuidadosamente las necesidades y capacidades específicas de tu proyecto.

# Separando la base de datos a un microservicio

1. En nuestras variables de entorno agregamos `MYSQL_SERVICE_PORT` y en nuestro `config.js` agregamos:
```js
mysqlService: {
    port: process.env.MYSQL_SERVICE_PORT || '',
},
```

2. En la raíz del proyecto creamos un directorio `mysql` con un `index.js` y un `network.js`, el primero con:
```js
const express = require('express');
const bodyParser = require('body-parser');

const config = require('../config');
const router = require('./network');

const app = express();

app.use(bodyParser.json());

// RUTAS
app.use('/', router);

app.listen(config.mysqlService.port, () => {
    console.log('Servicio de mysql escuchando en el puerto: ', config.mysqlService.port);
});
```
Y el segundo con:
```js
const express = require('express');

const response = require('../network/response');
const store = require('../store/mysql');

const router = express.Router();

router.get('/:table', list);
router.get('/:table/:pk/:id', get);
router.post('/:table/:pk/:action', upsert);
router.put('/:table/:pk/:action', upsert);
router.delete('/:table/:pk/:id', remove);
router.get('/:table/:pk/:key/:value', query);

async function list(req, res, next) {
    let tabla = {
        name: req.params.table,
    };
    const datos = await store.list(tabla);
    response.success(req, res, datos, 200);
}

async function get(req, res, next) {
    let tabla = {
        name: req.params.table,
        pk: req.params.pk,
    };
    const datos = await store.get(tabla, req.params.id);
    response.success(req, res, datos, 200);
}

async function upsert(req, res, next) {
    let tabla = {
        name: req.params.table,
        pk: req.params.pk,
    };
    const datos = await store.upsert(tabla, req.body, req.params.action);
    response.success(req, res, datos, 200);
}

async function remove(req, res, next) {
    let tabla = {
        name: req.params.table,
        pk: req.params.pk,
    };
    const datos = await store.remove(tabla, req.params.id);
    response.success(req, res, datos, 200);
}

async function query(req, res, next) {
    let tabla = {
        name: req.params.table,
        pk: req.params.pk,
    };
    let key = req.params.key;
    let value = req.params.value;
    let query = {};
    query[key] = value;
    const datos = await store.query(tabla, query);
    response.success(req, res, datos, 200);
}

module.exports = router;
```

# Conectando con nuestro microservicio de datos

Para que él esto de nuestros microservicios puedan consumir del microservico de datos, necesitamos cambiar el store que inyectamos en sus controladores, pero primero vamos a crearlo:

1. En el directorio `store` en la raíz vamos a agregar un archivo `remote-mysql` con:
```js
const Remote = require('./remote');
const config = require('../config');

module.exports = new Remote(config.mysqlService.host, config.mysqlService.port);
```

Este será el archivo que nos permitirá obtener el store a partir de instancias de un objeto `Remote` que vamos a definir.

2.  Ahora creemos el archivo `remote.js` en la misma ruta, en este archivo definiremos una función constructora, que recibirá el `host` y el `port` de donde deberá hacer las peticiones de persistencia, y tendrá los métodos que le permitirán a los demás microservicios realizar los distintos tipos de solicitudes, estos métodos crean las respectivas peticiones a la ruta de atención del microservicio de datos, el resultado sería:

```js
const request = require('request');

function createRemoteDB(host, port) {
    const URL = 'http://'+host+':'+port;

    function list(table) {
        return req('GET', table.name);
    }

    function get(table, id) {
        return req('GET', `${table.name}/${table.pk}/${id}`);
    }

    function upsert(table, data, action) {
        if(action == 'insert') return req('POST', `${table.name}/${table.pk}/${action}`, data);
        if(action == 'update') return req('PUT', `${table.name}/${table.pk}/${action}`, data);
    }

    function query(table, query) {
        let key = Object.keys(query)[0];
        let value = query[key];
        return req(`GET`, `${table.name}/${table.pk}/${key}/${value}`)
    }

    function remove(table, id) {
        return req('DELETE', `${table.name}/${table.pk}/${id}`);
    }

    function req(method, table, data) {
        let url = URL + '/' + table;
        let body = '';

        if(data) {
            body = JSON.stringify(data);
        }

        return new Promise((resolve, reject) => {
            request({
                method,
                headers: {
                    'content-type': 'application/json',
                },
                url,
                body,
            }, (err, req, body) => {
                if(err) {
                    console.error('Error con la base de datos remota', err);
                    return reject(err.message);
                }

                const resp = JSON.parse(body);
                return resolve(resp.body);
            });
        })
    }

    return {
        list,
        get,
        upsert,
        query,
        remove,
    };
}

module.exports = createRemoteDB;
```

3. Ya está casi todo preparado, ahora vamos a cambiar el store que inyectamos en el `index.js` de nuestras entidades, antes:
```js
const store = require('../../../store/mysql');
```
Ahora quedarían:
```js
const store = require('../../../store/remote-mysql');
```

4. También se deberán realizar ajustes en los controladores, ya que ahora nuestro método `query` de nuestro store va a enviar un array con los resultados, por lo que donde se use, podría ser necesario hacer ajustes como:
```js
const dataUser = (await store.query(TABLAUSERS, { 
    correoElectronico: correoElectronico,
}))[0];
```
> Esto si solo necesitamos un registro, como en el caso de busqueda por correo.

# Gestión de Microservicios con PM2

PM2 es un administrador de procesos demonio que lo ayudará a administrar y mantener Su solicitud en línea 24/7

## FUNCIONES

Un conjunto completo de características para el entorno de producción, creado con una Comunidad mundial de desarrolladores y empresas.

* CONFIGURACIÓN DE COMPORTAMIENTO
* COMPATIBILIDAD CON MAPAS DE ORIGEN
* INTEGRACIÓN DE CONTENEDORES
* VER Y RECARGAR
* ADMINISTRACIÓN DE REGISTROS
* MONITORIZACIÓN
* SISTEMA DE MÓDULOS
* RECARGA MÁXIMA DE MEMORIA
* MODO DE CLÚSTER
* RECARGA EN CALIENTE
* FLUJO DE TRABAJO DE DESARROLLO
* SCRIPTS DE INICIO
* FLUJO DE TRABAJO DE IMPLEMENTACIÓN
* PAAS COMPATIBLE
* MONITORIZACIÓN DE KEYMETRICS
* API

## Instalación y uso de PM2

Para su instalación basta con correr `sudo npm install pm2 -g` esto agregará el módulo como dependencia global.

1. Cuando necesitemos ver los logs que se están manejando con pm2, corremos:
```bash
pm2 logs
```
> Si acabas de instalar el modulo todos los logs pertenecen a pm2

También podemos ver los logs de un solo servicio, para esto necesitamos su id o su nombre, que podemos obtener con `pm2 status`, quedaria así:
```bash
pm2 logs 0
```
o
```bash
pm2 logs api-auth
```

2. Para los procesos activos de nuestra propiedad corremos:
```bash
pm2 status
```

3. Para crear procesos podemos correr:
```bash
pm2 start api/index.js
```

También podemos agregarles un nombre con:
```bash
pm2 start api/index.js --name api-auth
```

4. Para parar los procesos podemos correr, el siguiente comando tambien con su id o nombre:
```bash
pm2 stop 0
```

> Si se quiere parar varios puedes correr `pm2 stop 0 1`

5. Si se desea reinicar algun servcio basta con correr:
```bash
pm2 restart 0
```
> Con el `id` del proceso.

6. Para eliminar los procesos detenidos, podemos correr por id:
```bash
pm2 delete 0
```
también podemos correr
```bash
pm2 kill
```
Para acacbar con pm2

7. Si quieres que un proceso se reinicie solo en caso de fallo puedes usar:
```bash
pm2 start <nombre_del_archivo> --watch
```

8. Si tus procesos se corren todos sobre un `index.js` podrías tener conflictos con los logs, ya que podrían almacenarían en la misma parte, por eso es recomendable asignarle un nombre a tus procesos.

## Archivo de configuración de PM2

Este módulo es opcional, pero es una buena practica para levantar o reiniciar nuestros servicios, para esto vamos a crear un archivo `ecosystem.config.js` en la raíz, con:
```js
module.exports = {
    apps: [
        {
            name: "API-AUTH",
            script: "src/microservices/MSAuth/index.js",
            instances: 1,
            autorestart: true,
            watch: false,
            max_memory_restart: "2G",
            env: {
                NODE_ENV: "development",
            },
            env_production: {
                NODE_ENV: "production",
            },
        },
        {
            name: "API-MYSQL",
            script: "src/microservices/MSMySQL/index.js",
            instances: 1,
            autorestart: true,
            watch: false,
            max_memory_restart: "2G",
            env: {
                NODE_ENV: "development",
            },
            env_production: {
                NODE_ENV: "production",
            },
        },
    ],
};
```

> Se hizo una reestructuración de los folders

Para iniciar los servicios desde el archivo podemos correr:
```bash
pm2 start ecosystem.config.js --env [development|production]
```
> development o production dependiendo de la necesidad.