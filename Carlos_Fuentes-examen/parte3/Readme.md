Parte 3:



\## \*\*Arquitectura de la API\*\*



\- \*\*Lenguaje:\*\* Node.js

\- \*\*Framework:\*\* Express

\- \*\*Puerto:\*\* 3000

\- \*\*Variables de entorno:\*\*

```text

NODE\_ENV=development

DB\_HOST=db

DB\_NAME=examdb





-----------------------------



Archivos clave



1\. Dockerfile



* Imagen base: node:18-alpine
* Copia package.json y ejecuta npm install
* Copia el código fuente (server.js)
* Expone el puerto 3000
* CMD para ejecutar el servidor







2\. package.json



Incluye la información de la aplicación y dependencias:



{

&nbsp; "name": "parte3-api",

&nbsp; "version": "1.0.0",

&nbsp; "description": "API para examen Docker",

&nbsp; "main": "server.js",

&nbsp; "scripts": {

&nbsp;   "start": "node server.js"

&nbsp; },

&nbsp; "dependencies": {

&nbsp;   "express": "^4.18.2"

&nbsp; }

}







3\. server.js



Servidor Express simple con endpoints:



const express = require('express');

const app = express();

const port = 3000;



app.get('/', (req, res) => {

&nbsp; res.json({ mensaje: "API funcionando", db: process.env.DB\_HOST });

});



app.get('/salud', (req, res) => {

&nbsp; res.json({ status: "ok" });

});



app.listen(port, () => {

&nbsp; console.log(`API iniciada en puerto ${port}`);

});









-----------------------------



Construcción de la imagen



Desde la carpeta parte3/api:

docker build -t parte3-api:latest .





Ejecución del contenedor

docker run -d --name api-examen -p 3000:3000 parte3-api:latest





------------------------------



Prueba de la API



Endpoint principal /:

curl http://localhost:3000/

\# Resultado esperado: {"mensaje":"API funcionando","db":"db"}





Endpoint de salud /salud:

curl http://localhost:3000/salud

\# Resultado esperado: {"status":"ok"}



-----------------------------



Verificación y limpieza



Ver contenedor en ejecución:

docker ps



Ver logs del contenedor:

docker logs api-examen



Detener y eliminar contenedor:

docker stop api-examen

docker rm api-examen





