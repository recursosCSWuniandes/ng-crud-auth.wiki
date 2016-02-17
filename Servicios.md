# authServiceProvider

- `setValues`: Sobreescribe la configuración predeterminada.
- `getValues`: Obtiene la configuración actual.
- `setRoles`: Define los roles existentes
- `getRoles`: Obtiene la configuración actual de roles.

## Ejemplo setValues
```js
mod.config(['authServiceProvider', function (auth) {
    auth.setValues({
            apiUrl: 'api/users/',
            loginState: 'login',
            logoutRedirectState: 'login',
            registerState: 'register',
            forgotPassState: 'forgot',
            successState: 'home',
            forbiddenState: 'forbidden',
            loginURL: 'login',
            registerURL: 'register',
            logoutURL: 'logout',
            forgotPassURL: 'forgot',
            meURL: 'me'
        });
}]);
```
## Ejemplo setRoles
```js
mod.config(['authServiceProvider', function (auth) {
  auth.setRoles({
    'customer': [{
            id: 'correctionRequest',
            label: 'Corrections',
            icon: 'list-alt',
            state: 'correctionRequest'
        }, {
            id: 'translationRequest',
            label: 'Translations',
            icon: 'list-alt',
            state: 'translationRequest'
        }, {
            id: 'profile',
            label: 'Profile',
            icon: 'list-alt',
            state: 'profile'
        }],
    'translator': [{
            id: 'profile',
            label: 'Profile',
            icon: 'list-alt',
            state: 'profile'
        }, {
            id: 'skills',
            label: 'Skills',
            icon: 'list-alt',
            state: 'skills'
        }]});
}]);
```

## Configuración de AuthService
Los atributos de configuración de authService y sus valores por defecto son:
```javascript
{
    apiUrl: 'users', // URI raíz donde se encuentran los servicios de login, logout y registro
    successPath: '/product', //URI a la cual dirigirse después de autenticación exitosa
    loginPath: '/login', //Ruta de vista de login
    registerPath: '/register', //Ruta de vista de registro
    logoutRedirect: '/login', //URI a la cual redirigir después de logout
    loginURL: 'login', //URI de recurso de login
    registerURL: 'register', //URI de recurso de registro
    logoutURL: 'logout', //URI de recurso de logout
    nameCookie: 'user', //Nombre de la cookie donde se guardan datos de usuario
    forbiddenPath: '/forbidden' //URL de la plantilla de error 403
}
```

# authService
`authService` es el servicio que permite realizar acciones de autenticación. Ofrece las siguientes funciones:

- `getRoles`: Obtiene objeto actual de configuración de roles.
- `login`: Realiza una petición POST a la URL de login.
- `getConf`: Obtiene los parámetros de configuración actuales.
- `logout`: Realiza una petición GET a la URL de logout
- `register`: Realiza una petición POST a la URL de registro.
- `registration`: Redirige el navegador a la página de registro.
- `getCurrentUser`: Obtiene id y username del usuario actual.
- `goToLogin`: Redirige a la página de login.
- `goToBack`: Redirige a la página de login.
- `goToSuccess`: Redirige a la página de login exitoso.
- `goToForbidden`: Redirige a la página de error 403.