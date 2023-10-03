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
const response = require('../network/response');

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

module.exports = router;
```

# Conectando con nuestro microservicio de datos

