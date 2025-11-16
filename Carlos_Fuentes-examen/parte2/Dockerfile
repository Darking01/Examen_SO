# Imagen base
FROM python:3.11-slim

# Crear usuario no root
RUN useradd -m appuser

# Establecer directorio de trabajo
WORKDIR /app

# Copiar requirements primero
COPY requirements.txt .

# Instalar dependencias
RUN pip install --no-cache-dir -r requirements.txt

# Copiar aplicación
COPY . .

# Variable de entorno
ENV PORT=5000

# Exponer puerto
EXPOSE 5000

# Cambiar a usuario no root
USER appuser

# Ejecutar la aplicación
CMD ["python", "app.py"]
