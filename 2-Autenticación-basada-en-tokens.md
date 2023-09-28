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

2. Vamos ahora a hacer unos cambios en nuestro `controller.js` de la ruta `api/components/user`, en la función `upsert`, donde vamos a usar el método `upsert` pero de nuestro `auth` de la siguiente forma:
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

3. Por último, en nuestro `store/dummy.js` ajustamos nuestro método `upsert`, de la siguiente forma:
```js
const upsert = async (tabla, data) => {
    if(!db[tabla]) {
        db[tabla] = [];
    }
    
    db[tabla].push(data);
    return data;
};
```

# Autenticación login

Para nuestro login debemos entregar como respuesta satisfactoria un token de acceso, para esto tenemos que: 

1. En nuestro `/api/components/auth/controller.js` vamos a agregar otra función que acompañe a nuestro `upsert`, la llamaremos `login`, que tendrá la siguiente forma:
```js
async function login(username, password) {
    const data = await store.query(TABLA, { username: username});
    if (data.password === password) {
        // Generar Token
        return auth.sign(data);
    } else {
        throw new Error('Información invalida');
    }
}
```
Al final haremos los cambios en el `store`.

> No olvides cambiar el `return` y agregar también `const auth = require('../../../auth/index');`

2. Si agregaste la constante `auth` notaras que el path apunta a una dirección inexistente, para esto vamos a crear en la raíz del proyecto una carpeta `auth` con un `index.js` dentro, en este archivo definiremos una función `sign` que se encargara de devolver el `token`:
```js
const jwt = require('jsonwebtoken');

function sign(data) {
    return jwt.sign(data, 'secreto');
}

module.exports = {
    sign,
};
```

> No olvides agregar la dependencia `npm i jsonwebtoken`.

3. Ahora al igual que con `user` vamos a crear un archivo `network.js` dentro de `api/components/auth/` que hará de router para exponer nuestros servicios, este tendrá dentro:
```js
const express = require('express');

const response = require('../../../network/response')
const controller = require('./index');

const router = express.Router();
router.post('/login', login)

function login(req, res) {
    controller.login(req.body.username, req.body.password)
        .then((token) => {
            response.success(req, res, token, 200);
        })
        .catch(e => {
            response.error(req, res, 'Información ivalida', 400);
        });
}

module.exports = router;
```

4.  Luego tenemos que usar el `router` en nuestra app, para esto agregamos en nuestro `api/index.js` las siguientes líneas:
```js
...
const auth = require('./components/auth/network');
...
app.use('/api/auth', auth);
...
```

5. Por último, en nuestro `store/dummy.js` vamos a agregar una función `query`, con:
```js
const query = async (tabla, q) => {
    let coleccion = await list(tabla);
    let keys = Object.keys(q);
    let key = keys[0];
    return coleccion.filter( item => item[key] == q[key])[0] || null;
};
```

Ajustamos el método `list` con:
```js
const list = async (tabla) => {
    return db[tabla] || [];
};
```
Y agregamos `query` al `module.exports`.

# Autenticación: cifrar contraseñas para evitar problemas de seguridad

Para no guardar las contraseñas en crudo vamos a cifrarlas, para esto seguiremos los siguientes pasos:

1. Correr `npm i bcrypt` que será la dependencia que usaremos para cifrar esta información.
2. En nuestro `api/components/auth/controller.js` vamos a modificar nuestro `upsert`, ahora en lugar de pasar la `password` en crudo, vamos a usar `hash`, quedaría de la siguiente forma:
```js
async function upsert(data) {
    const authData = {
        id: data.id,
    };

    if (data.username) {
        authData.username = data.username;
    }
    if (data.password) {
        authData.password = await bcrypt.hash(data.password, 5);
    }

    return store.upsert(TABLA, authData);
}
```

Correremos el algoritmo entre `5` y `10` veces, no olvides agregar `const bcrypt = require('bcrypt');`.

3. Por supuesto, ahora también debemos modificar `login` en este archivo, para poder validar la contraseña que ahora es un `hash`, para esto lo reemplazamos por:
```js
async function login(username, password) {
    const data = await store.query(TABLA, { username: username});
    return bcrypt.compare(password, data.password)
    .then(sonIguales => {
        if (sonIguales) {
            // Generar Token
            return auth.sign(data);
        } else {
            throw new Error('Información invalida');
        }
    });
}
```

# Autenticación: gestión de permisos

Vamos a agregar un `middleware` para evitar que usuarios no autorizados lleguen a la capa de negocio, para esto haremos lo siguiente:

1. En nuestra ruta `api/components/user/` vamos a crear un archivo `secure.js` con:
```js
const auth = require('../../../auth');

module.exports = function checkAuth(action) {

    function middlewware(req, res, next) {
        switch(action) {
            case 'update':
                let owner = req.body.id;
                auth.check.own(req, owner);
                next();
                break;
            default:
                next();
        }
    }

    return middlewware;
};
```

2. Ahora en nuestro `auth/index.js` en la raíz del proyecto vamos a agregar el objeto `check`, además vamos a agregar nuestro `secret` a las variables de entorno, agregar unos métodos para decodificar la cabecera, recuperar el token y ver su valides, así:
```js
const jwt = require('jsonwebtoken');
const config = require('../config');
const secret = config.jwt.secret;

function sign(data) {
    return jwt.sign(data, secret);
}

function getToken(auth) {
    if (!auth) {
        throw new Error('No viene Token');
    }
    if (auth.indexOf('Bearer ') === -1) {
        throw new Error('Formato invalido');
    }

    let token = auth.replace('Bearer ', '');
    return token;
}

function verify(token) {
    return jwt.verify(token, secret);
}

function decodeHeader(req) {
    const authorization = req.headers.authorization || '';
    const token = getToken(authorization);
    const decoded = verify(token);

    req.user = decoded;

    return decoded;
}

const check = {
    own: function(req, owner) {
        const decoded = decodeHeader(req);
        console.log(decoded);
    },
};

module.exports = {
    sign,
    check,
};
```

3. En nuestro `config.js` en la raíz agregamos:
```js
module.exports = {
    api: {
        port: process.env.API_PORT || 3000,
    },
    jwt: {
        secret: process.env.JWT_SECRET || 'notasecret!',
    },
};
```

# Comprobar verificación con token

Ya estamos devolviendo el token cuando el usuario inicia sesión, podemos continuar con el caso para editar usuario, para esto vamos a:

1. En nuestro `auth/index.js` para nuestro objeto `check` vamos a agregar la línea de validación de `id`:
```js
const check = {
    own: function(req, owner) {
        const decoded = decodeHeader(req);
        // Comprobar si es o no propio
        if (decoded.id !== owner) {
            throw new Error('No puedes hacer esto');
        }
    },
};
```

2. Y tenemos que agregar el `middleware` en nuestro `router.put` del archivo `api/components/user/network.js`:
```js
router.put('/', secure('update'), upsert);
```
> No olvidar agregar el `const secure = require('./secure');`

# Gestión avanzada de errores: Throw

Para la gestión de nuestros errores tenemos que hacer dos cambios importantes, el primero es dejar de enviar la traza completa del error lo cual sería un problema de seguridad, y también vamos a hacer ajustes para nuestro status code.

1.  Vamos a crear un middleware que maneje los errores, para esto creamos un archivo `errors.js` en `/network/` con:
```js
const response = require('./response');

function errors(err, requ, res, next) {
    console.error('[error]', err);

    const message = err.message || 'Error interno';
    const status = err.statusCode || 500;

    response.error(req, res, message, status);
}

module.exports = errors;
```

2. Ahora tenemos que definirlo como el ultimo `middleware`, para esto en nuestro `api/index.js` lo agregaremos antes del `app.listen`.
```js
app.use(errors);
```
> No olvidar agregar `const errors = require('../network/errors.js');`

3. Para nuestro `statusCode` vamos a crear un modelo base para la creación de nuestros errores, para esto creamos un archivo `error.js` en una nueva carpeta en la raíz `utils`, donde iran las utilidades del proyecto, con:
```js
function err(message, code) {
    let e = new Error(message);

    if(code) {
        e.statusCode = code;
    }

    return e;
}

module.exports = err;
```

4. Todas las líneas en donde lancemos un error con `throw new Error()` la definición nativa de errores, vamos a reemplazarlas por, `throw error('Información invalida', 418);`
> No olvidar agregar `const error = require('rutaVariable/utils/error');`

5. También puedes reemplazar los `.catch` por ejemplo: en lugar de:
```js
function get(req, res) {
    controller.get(req.params.id)
        .then((user) => {
            response.success(req, res, user, 200);
        })
        .catch((err) => {
            response.error(req, res, err.message, 500);
        });
};
```
podríamos poner:
```js
function get(req, res, next) {
    controller.get(req.params.id)
        .then((user) => {
            response.success(req, res, user, 200);
        })
        .catch(next);
};
```