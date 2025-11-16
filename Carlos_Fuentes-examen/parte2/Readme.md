Parte 2: 



Aplicación (app.py)



* Endpoints:

&nbsp;	/ → {"mensaje": "Examen Docker", "estudiante": "Carlos Fuentes Rapalo"}

&nbsp;	/salud → {"status": "ok"}

* Puerto configurable con PORT (default 5000)
* Mensaje de inicio: Aplicación iniciada en puerto {PORT}



Dockerfile



* Imagen base: python:3.11-slim
* Directorio de trabajo: /app
* Instalación de dependencias desde requirements.txt
* Usuario no root: appuser
* Puerto expuesto: 5000
* CMD para ejecutar aplicación
* .dockerignore incluye \_\_pycache\_\_, .git, .env y otros









Comandos para construir y ejecutar

docker build -t mi-app-python:examen .

docker run -d --name app-examen -p 5000:5000 mi-app-python:examen



Probar endpoints

curl http://localhost:5000/

curl http://localhost:5000/salud



