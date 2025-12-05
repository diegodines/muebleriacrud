# Usamos una imagen ligera de Nginx
FROM nginx:alpine

# Copiamos tus archivos HTML/JS a la carpeta pública de Nginx
COPY . /usr/share/nginx/html

# Exponemos el puerto 80 (el estándar web)
EXPOSE 80

# Nginx se inicia solo, no necesitamos CMD extra