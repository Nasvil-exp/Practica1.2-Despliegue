# Práctica 1.2 - Despliegue de una aplicación web LAMP

**Alumno:** Alejandro Gallego Sánchez  
**Curso:** 2.º DAW

## 1. Introducción

En esta práctica he realizado el despliegue de una aplicación web conectada a una base de datos MySQL en una instancia de Ubuntu Server de AWS Academy.

Para realizarla, he aprovechado el servidor LAMP que instalé y configuré anteriormente en la práctica 1.1. También he creado un script de Bash para automatizar parte del proceso de despliegue.

## 2. Descarga de la aplicación web

Para comenzar, he utilizado la aplicación web proporcionada por el profesor en el siguiente repositorio:

https://github.com/josejuansanchez/iaw-practica-lamp

He clonado el repositorio y he copiado los archivos de la aplicación al directorio `/var/www/html/`, que es el directorio desde el que Apache sirve las páginas web.

## 3. Configuración de la base de datos

He creado una base de datos en MySQL llamada `lamp_db` y una tabla llamada `users`, en la que se almacena la información de los usuarios.

La tabla contiene los siguientes campos:

- `id`: identificador del usuario.
- `name`: nombre del usuario.
- `age`: edad del usuario.
- `email`: correo electrónico del usuario.

Una vez creada la base de datos, he configurado el archivo `config.php` con los datos necesarios para establecer la conexión entre la aplicación web y MySQL.

## 4. Automatización del despliegue

Para facilitar el despliegue de la aplicación, he creado un script de Bash llamado `deploy.sh`, que se encuentra dentro del directorio `scripts`.

Con este script he automatizado las siguientes tareas:

1. Descargar el repositorio de la aplicación si todavía no está descargado.
2. Comprobar que existe el directorio `src`.
3. Copiar los archivos de la aplicación a `/var/www/html/`.
4. Conservar el archivo `config.php` para no perder la configuración de la base de datos.
5. Configurar los permisos de los archivos.
6. Comprobar que la configuración de Apache es correcta.
7. Reiniciar el servicio de Apache.

Antes de ejecutar el script, he comprobado que no tuviera errores de sintaxis mediante el siguiente comando:

`bash -n scripts/deploy.sh`

## 5. Comprobación del despliegue

Después de ejecutar el script, he realizado una petición HTTP desde la terminal para comprobar que el servidor respondía correctamente.

Para ello, he utilizado el siguiente comando:

`curl -I http://localhost/`

He obtenido una respuesta `HTTP/1.1 200 OK`, lo que me ha permitido comprobar que Apache respondía correctamente.

![Comprobación del despliegue](capturas/Captura7.png)

## 6. Comprobación de la aplicación web

Una vez terminado el despliegue, he accedido a la aplicación desde el navegador para comprobar su funcionamiento y su conexión con la base de datos.

La aplicación permite realizar las operaciones básicas de un CRUD:

- Consultar usuarios.
- Añadir nuevos usuarios.
- Editar usuarios existentes.
- Eliminar usuarios.

En la siguiente captura muestro la aplicación web funcionando correctamente.

![Aplicación web funcionando](capturas/CapturaWeb.png)

## 7. Archivos del repositorio

He organizado los archivos de la práctica de la siguiente manera:

- `scripts/install_lamp.sh`: script que utilicé para instalar el servidor LAMP.
- `scripts/deploy.sh`: script que he creado para automatizar el despliegue.
- `scripts/.env.example`: archivo de ejemplo de las variables de configuración.
- `conf/000-default.conf`: archivo de configuración de Apache.
- `php/index.php`: archivo PHP utilizado para comprobar el funcionamiento del servidor.
- `capturas/`: directorio donde he guardado las capturas de la práctica.
- `.gitignore`: archivo que he utilizado para evitar subir información privada al repositorio.
- `README.md`: documentación del trabajo realizado.

## 8. Conclusión

Con esta práctica he aprendido a desplegar una aplicación web en un servidor LAMP y a conectarla con una base de datos MySQL.

También he aprendido a automatizar parte del despliegue mediante scripts de Bash, configurar los permisos de los archivos y comprobar el funcionamiento del servidor desde la terminal y el navegador.

Por último, he utilizado Git y GitHub para guardar, organizar y documentar el trabajo realizado.