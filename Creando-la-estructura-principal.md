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

const list = async (tabla) => {
    return db[tabla];
};

const get = async (tabla, id) => {
    let coleccion = await list(tabla);
    return coleccion.filter( item => item.id == id)[0] || null;
};

const upsert = async (tabla, data) => {
    db[tabla].push(data);
    return data;
};

const remove = async (tabla, id) => {
    const index = db[tabla].findIndex((item) => item.id == id);
    if(index >= 0) {
        db[tabla].splice(index, 1);
    }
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
router.get('/', async (req, res) => {
    try {
        const lista = await controller.list();
        response.success(req, res, lista, 200);
    } catch (error) {
        response.error(req, res, error.message, 500);
    }
    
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

# Rutas para usuarios

1. Vamos a crear un archivo `index.js` en nuestro `api/components/user` con:
```js
const ctrl = require('./controller');
const store = require('../../../store/dummy');

module.exports = ctrl(store);
```

> Con esto claramente hay que cambiar nuestro `controller.js`

2. En nuestro `controller.js` vamos a reemplazar nuestra estructura anterior para poder recibir el store de forma inyectada, quedaría así:
```js
const nanoid = require('nanoid');
const TABLA = 'user';

module.exports = function (injectedStore) {
    let store = injectedStore;
    if (!store) {
        store = require('../../../store/dummy');
    }
    function list() {
        return store.list(TABLA);
    }

    function get(id) {
        return store.get(TABLA, id);
    }

    function upsert(data) {
        let name = data.name;
        let id = data.id;
        if (!name) {
            return Promise.reject('No se indico la información necesaria');
        }
        if(!id) {
            id = nanoid();
        }

        const user = {
            id,
            name
        };
        return store.upsert(TABLA, user);
    }

    function remove(id) {
        if(!id) {
            return Promise.reject('No se indico el id del usario');
        }
        return store.remove(TABLA, id);
    }

    return {
        list,
        get,
        upsert,
        remove,
    };
};
```
3. Y actualizamos las rutas del CRUD en nuestro `router` del archivo `network.js` con:
```js
const express = require('express');

const response = require('../../../network/response')
const controller = require('./index');

const router = express.Router();
router.get('/', list);
router.get('/:id', get);
router.post('/', upsert);
router.put('/', upsert);
router.delete('/:id', remove);

async function list(req, res) {
    try {
        const lista = await controller.list();
        response.success(req, res, lista, 200);
    } catch (error) {
        response.error(req, res, error.message, 500);
    }
    
}

function get(req, res) {
    controller.get(req.params.id)
        .then((user) => {
            response.success(req, res, user, 200);
        })
        .catch((err) => {
            response.error(req, res, err.message, 500);
        });
};

function upsert(req, res) {
    controller.upsert(req.body)
        .then((user) => {
            response.success(req, res, user, 201);
        })
        .catch((err) => {
            response.error(req, res, err.message, 500);
        });
};

function remove(req, res) {
    controller.remove(req.params.id)
        .then(() => {
            response.success(req, res, "Registro eliminado", 202);
        })
        .catch((err) => {
            response.error(req, res, err.message, 500);
        });
};

module.exports = router;
```

4. Y para poder trabajar con `JSON` en nuestro `index.js` de la raíz, quedaría:
```js
const express = require('express');
const bodyParser = require('body-parser');

const config = require('../config.js');
const user = require('./components/user/network');

const app = express();

app.use(bodyParser.json());

// ROUTER
app.use('/api/user', user);

app.listen(config.api.port, () => {
    console.log('Api escuchando en el puerto ', config.api.port);
});
```

> No olvides correr `npm i body-parser nanoid@2.0.0`. 

# Documentación de nuestra API

Para documentar nuestra `API` usaremos `swagger`, [swagger editor](https://editor.swagger.io/) que nos permitira exportar como `JSON` para guardar un archivo `swagger.json` dentro del directorio `api`, y en nuestro `api/index.js` vamos a agregar:

```js
...
const swaggerUi = require('swagger-ui-express');
...
const swaggerDoc = require('./swagger.json');

app.use('/api/user', user);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDoc));
...
``` 

Para que nuestra documentación pueda verse desde `/api-docs`, no olvides agregar la de pendencia `npm i swagger-ui-express`.

# JWT: Gestión de acceso

## Anatomía de un JWT
JWT es un estándar de la industria que nos permite manejar demandas de información entre dos clientes. . Un JSON Web Token es un estándar que nos permite generar demandas entre 2 clientes de manera segura. Un JWT está encriptado, pero tiene 3 partes principales divididas por"." (punto)

1. Header: Contiene los archivos de configuración (el tipo y el algoritmo de encriptación)
2. Payload: Guarda la información de nuestros usuarios
3. Signature: es la firma que contiene el header codificado más el payload codificado, para poder dar acceso a un contenido, este deberá de ser firmado con un secret, que es la clave secreta con la que se firman los tokens, misma que solo la deberá de conocer el backend.

Dentro del payload tenemos información que puede ser relevante para la autorización tal como:

* La expiración
* Id's
* Nombres
* etc . Es importante saber que los JWT acabarán firmando mucha parte de la comunicación, por lo que no es recomendable que mucha información viaje, esto puede acabar alentando tu aplicación.

# Autenticación: registro

1. En nuestra ruta `api/components` vamos a crear una nueva entidad `auth`, para esto creamos un archivo `inde.js` y otro `controller.js` dentro de una carpeta `api/components/auth` con lo siguiente:

En el `index.js` agregamos:
```js
const ctrl = require('./controller');
const store = require('../../../store/dummy');

module.exports = ctrl(store);
```

Ahora en el `controller.js` agregamos:
```js
const TABLA = "auth";

module.exports = function (injectedStore) {
    let store = injectedStore;
    if (!store) {
        store = require('../../../store/dummy');
    }

    function upsert(data) {
        const authData = {
            id: data.id,
        };

        if (data.username) {
            authData.username = data.username;
        }
        if (data.password) {
            authData.password = data.password;
        }

        return store.upsert(TABLA, authData);
    }

    return {
        upsert,
    };
};
```

2. Vamos ahora a hacer unos cambios en nuestro `controller.js` de la ruta `api/components/user`, en la función `upsert`, donde vamos a usar el metodo `upsert` pero de nuestro `auth` de la siguiente forma:
```js
async function upsert(body) {
        const user = {
            id: body.id,
            name: body.name,
            username: body.username,
        };
        if (!user.name) {
            return Promise.reject('No se indico la información necesaria');
        }
        if(!user.id) {
            user.id = nanoid();
        }

        if (body.password && body.username) {
            await auth.upsert({
                id: user.id,
                username: user.username,
                password: body.password,
            });
        }
        return store.upsert(TABLA, user);
    }
```

> no olvides agregar `const auth = require('../auth');`

Esto con el fin de proteger la información de nuestros usuarios.

3. Por ultimo en nuestro `store/dummy.js` ajustamos nuestro metodo `upsert`, de la siguiente forma:
```js
const upsert = async (tabla, data) => {
    if(!db[tabla]) {
        db[tabla] = [];
    }
    
    db[tabla].push(data);
    return data;
};
```