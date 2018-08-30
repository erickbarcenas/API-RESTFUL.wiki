# ¿Qué es una API RESTFUL?

Una API [es una forma de describir la forma en que los programas o los sitios webs intercambian datos](https://juanda.gitbooks.io/webapps/content/api/arquitectura-api-rest.html).

REST (Representational State Transfer) es una arquitectura que se ejecuta sobre HTTP y crea intercambio de datos por medio de una red.
RESTful hace referencia a un servicio web que implementa la arquitectura REST 100%, es decir, utiliza los Verbos http:

post-->Crear nuevos recursos

Put---->significaría cambiar TODOS los datos

Get---->Consultarlos

Delete->Borrarlos

Patch -->Cambiar solo ciertos datos 


RECURSO (URI)  ->  OPERACIÓN (verbos HTTP) ->   RESULTADO (código de estado HTTP)

## [Slim](https://www.elserver.com/slim-mini-framework-rest-para-php/)

Slim es un excelente framework MVC que nos permite crear aplicaciones rápidamente sin levantar una infresctructura llena de módulos y opciones que no vamos a utilizar. 
Si su sitio web o aplicación necesita controlar muchas rutas muy diferentes y cientos de objetos, conviene inclinarse por otras opciones como Laravel.

Con fines de mostrar cómo la misma URL para distintos pedidos HTTP (GE, POST, PUT, DELETE) tiene un callback diferente, se muestran los siguientes ejemplos:
```php
$app->get('/articles/(:id)', function ($id) {
    // Devuelve una lista de articulos o un articulo en particular
});

$app->post('/articles/', function () {
    // Crea un articulo
});

$app->put('/articles/:id', function ($id) {
    // Modifica un articulo
});

$app->delete('/articles/:id', function ($id) {
    // Borra un artículo
});
```
