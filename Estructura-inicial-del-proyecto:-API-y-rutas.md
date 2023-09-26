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