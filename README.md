# Práctica 1.2 - Despliegue de una aplicación web LAMP

**Alejandro Gallego Sánchez · 2.º DAW**

## Preparar el servidor

Entré por SSH en la instancia EC2 con Ubuntu y aproveché el servidor LAMP que ya había instalado en la práctica 1.1. Dejé habilitado el puerto 80 en el grupo de seguridad para comprobar la web desde el navegador.

```powershell
ssh Pactica1
```

Ya en Ubuntu, descargué el repositorio y entré en la carpeta de la práctica.

```bash
git clone https://github.com/Nasvil-exp/Practica1.2-Despliegue.git ~/Practica1.2-Despliegue
cd ~/Practica1.2-Despliegue
systemctl is-active apache2 mysql
php -v
```

Si parto de un Ubuntu sin LAMP, preparo el servidor con el script de este repositorio y vuelvo a la raíz del proyecto.

```bash
cd scripts
chmod +x install_lamp.sh
sudo ./install_lamp.sh
cd ..
```

## Desplegar la aplicación con MySQL

Partí de un servidor con Apache, PHP y MySQL activos. Descargué el código original, creé la base de datos `lamp_db` e importé la tabla `users`. En estos comandos uso el usuario local `lamp_app`. Cambia `CAMBIA_ESTA_CLAVE` por tu contraseña.

```bash
git clone https://github.com/josejuansanchez/iaw-practica-lamp.git /tmp/iaw-practica-lamp
sudo mysql
```

```sql
CREATE DATABASE IF NOT EXISTS lamp_db CHARACTER SET utf8mb4;
CREATE USER IF NOT EXISTS 'lamp_app'@'localhost' IDENTIFIED BY 'CAMBIA_ESTA_CLAVE';
GRANT SELECT, INSERT, UPDATE, DELETE ON lamp_db.* TO 'lamp_app'@'localhost';
EXIT;
```

En una base de datos recién creada, importé el SQL y comprobé la tabla.

```bash
sudo mysql lamp_db < /tmp/iaw-practica-lamp/db/database.sql
sudo mysql lamp_db -e 'DESCRIBE users;'
```

En mi primera instalación hice la copia a mano en un directorio web limpio. Este bloque es la alternativa al script de copia de más abajo. Después seguí con `config.php`.

```bash
sudo cp -r /tmp/iaw-practica-lamp/src/. /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
sudo apache2ctl configtest
sudo systemctl restart apache2
```

Preparé `config.php` antes de ejecutar el despliegue. Puse `localhost` en `DB_HOST`, `lamp_db` en `DB_NAME`, `lamp_app` en `DB_USER` y la misma contraseña de MySQL en `DB_PASSWORD`. Mantuve la línea de conexión de PHP.

```bash
sudo cp -n /tmp/iaw-practica-lamp/src/config.php /var/www/html/config.php
sudo nano /var/www/html/config.php
```

Desde la carpeta de la práctica comprobé la sintaxis y ejecuté el script para automatizar la copia. [`deploy.sh`](scripts/deploy.sh) copia la aplicación, conserva `config.php`, asigna los archivos a `www-data` y comprueba y reinicia Apache.

```bash
chmod +x scripts/deploy.sh
bash -n scripts/deploy.sh
./scripts/deploy.sh
curl -I http://localhost/
```

Con `HTTP 200`, abrí `http://IP_PUBLICA_EC2/` y probé a listar, añadir, editar y borrar un usuario. Si falla la aplicación, reviso el error de Apache.

```bash
sudo tail -n 30 /var/log/apache2/error.log
```

[Respuesta HTTP](capturas/Captura7.png) · [Aplicación funcionando](capturas/CapturaWeb.png)

## Subir la documentación

Desde la carpeta del repositorio revisé los cambios, añadí el README y las capturas y los subí a GitHub.

```bash
git status --short
git add README.md capturas/
git diff --cached --name-only
git commit -m "Documentar los comandos de la práctica"
git push origin main
```
