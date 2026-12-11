# Práctica 1.2 - Despliegue de una aplicación web LAMP

**Alejandro Gallego Sánchez · 2.º DAW**

## Preparar el servidor

Hice las pruebas en mi EC2 con Ubuntu y reutilicé LAMP de la práctica 1.1. Para reproducir el enunciado en OpenStack, creo una instancia Ubuntu, le asocio una IP flotante y habilito TCP 22, 80 y 443 en su grupo de seguridad. Puedo permitir ICMP para comprobar la conexión con `ping`.

Si necesito crear un par de claves, ejecuto esto en PowerShell e importo `practica12_ed25519.pub` en OpenStack antes de lanzar la instancia con esa clave.

```powershell
ssh-keygen -t ed25519 -f .\practica12_ed25519
```

Me conecto usando la clave y la IP asociadas a la instancia. En mi EC2 reutilicé el alias `Pactica1`.

```powershell
# OpenStack
ssh -i .\practica12_ed25519 ubuntu@IP_FLOTANTE
# EC2 con el alias configurado
ssh Pactica1
```

Ya en Ubuntu, descargo el repositorio.

```bash
git clone https://github.com/Nasvil-exp/Practica1.2-Despliegue.git ~/Practica1.2-Despliegue
cd ~/Practica1.2-Despliegue
```

Si parto de un Ubuntu sin LAMP, preparo el servidor con el script de este repositorio y vuelvo a la raíz del proyecto.

```bash
cd scripts
chmod +x install_lamp.sh
sudo ./install_lamp.sh
cd ..
```

Comprobé los servicios y la versión de PHP antes de desplegar.

```bash
systemctl is-active apache2 mysql
php -v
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

Con `HTTP 200`, abrí `http://IP_FLOTANTE/` en OpenStack o `http://IP_PUBLICA_EC2/` en EC2 y probé a listar, añadir, editar y borrar un usuario. Si falla la aplicación, reviso el error de Apache.

```bash
sudo tail -n 30 /var/log/apache2/error.log
```

[Respuesta HTTP](capturas/Captura7.png) · [Aplicación funcionando](capturas/CapturaWeb.png)

## Subir la documentación

Desde la carpeta del repositorio revisé y subí el README y las capturas. En GitHub, añado al profesor desde **Settings → Collaborators** para la entrega.

```bash
git status --short
git add README.md capturas/
git diff --cached --name-only
git commit -m "Documentar los comandos de la práctica"
git push origin main
```

[Enunciado de la práctica 1.2](https://josejuansanchez.org/daw/practica-01-02/index.html)
