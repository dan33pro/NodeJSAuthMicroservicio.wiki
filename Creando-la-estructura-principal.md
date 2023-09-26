# Estructura inicial del proyecto: API y rutas

1. Inicializamos con `npm init`, valores por default, luego creamos nuestro `index.js` en un nuevo directorio `api` con:

```js
const express = require('express');

const config = require('../config.js');
const user = require('./components/user/network');

const app = express();

// ROUTER
app.use('/api/user', user);

app.listen(config.api.port, () => {
    console.log('Api escuchando en el puerto ', config.api.port);
});
```

> Instalar express con `npm i express`

2. Ahora creamos nuestro `config.js` en la raíz del proyecto con:

```js
module.exports = {
    api: {
        port: process.env.API_PORT || 3000,
    }
}
```

3. Dentro del directorio `api` creamos la estructura de directorios `components/user/` con un archivo dentro `network.js` con:

```js
const express = require('express');

const response = require('../../../network/response')

const router = express.Router();

router.get('/', (req, res) => {
    response.success(req, res, 'Todo correcto', 200);
});

module.exports = router;
```

4. Ahora, en la raíz del proyecto, creamos un directorio `network` con un archivo `response.js` con:

```js
exports.success = (req, res, message, status) => {
    let statusCode = status || 200;
    let ststausMessage = message || '';


    res.status(statusCode).send({
        error: false,
        status: statusCode,
        body: ststausMessage,
    });
};

exports.error = (req, res, message, status) => {
    let statusCode = status || 500;
    let ststausMessage = message || 'Internal server error';

    res.status(statusCode).send({
        error: true,
        status: statusCode,
        body: ststausMessage,
    });
};
```

# Aislar el código de la base de datos

1. Vamos a crear una carpeta `store` en la raíz del proyecto, para la parte de nuestro almacenamiento, por ahora será falsa, en lo que avanzamos con el proyecto, dentro de esta creamos un `dummy.js` con:

```js
const db = {
    'user': [
        {id: 1, name: 'Carlos'},
    ],
};

const list = (tabla) => {
    return db[tabla];
};

const get = (tabla, id) => {
    let coleccion = list(tabla);
    return coleccion.filter( item => item.id == id)[0] || null;
};

const upsert = (tabla, data) => {
    let coleccion = list(tabla);
    db[coleccion].push(data);
};

const remove = (tabla, id) => {
    return true;
};

module.exports = {
    list,
    get,
    upsert,
    remove,
};
```

2. En nuestro `network.js` de `api/components/user` vamos a agregar:

```js
...
const controller = require('./controller');
...
```

Y modificamos nuestro `router.get` por:

```js
router.get('/', (req, res) => {
    const lista = controller.list();
    response.success(req, res, lista, 200);
});
```

> Ya que acá solo deberá manejarse la parte de network

3. Creamos en esta misma ruta un archivo `controller.js` con:

```js
const store = require('../../../store/dummy');
const TABLA = 'user';

function list() {
    return store.list(TABLA);
}

module.exports = {
    list,
};
```