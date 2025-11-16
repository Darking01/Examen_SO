Ejercicio 1.1:

Descargar imagen de nginx:
```bash
docker pull nginx:alpine

Crear y ejecutar contenedor en segundo plano:
docker run -d --name web-examen -p 8080:80 nginx:alpine

Verificar contenedor:
docker ps

Obtener logs:
docker logs web-examen

Inspeccionar contenedor y obtener IP:
docker inspect web-examen

Detener y eliminar contenedor:
docker stop web-examen
docker rm web-examen

------------------------------------------------------------


Ejercicio 1.2:

Crear volumen:
docker volume create datos-examen

Ejecutar contenedor PostgreSQL con volumen:
docker run -d --name db-examen -p 5432:5432 \
  -e POSTGRES_PASSWORD=examen123 \
  -e POSTGRES_DB=testdb \
  -v datos-examen:/var/lib/postgresql/data \
  postgres:15-alpine

Verificar persistencia de datos reiniciando contenedor:
docker stop db-examen
docker rm db-examen
docker run -d --name db-examen -p 5432:5432 \
  -e POSTGRES_PASSWORD=examen123 \
  -e POSTGRES_DB=testdb \
  -v datos-examen:/var/lib/postgresql/data \
  postgres:15-alpine
