# Práctica 1.2 · Desplegar una aplicación web LAMP

**Alejandro Gallego Sánchez · 2.º DAW**

## 1. Preparar Ubuntu y entrar por SSH

El enunciado usa OpenStack. Primero creo una clave en **PowerShell** en la carpeta donde quiero guardarla. Si ya tengo una clave para esa instancia, uso esa.

```powershell
ssh-keygen -t ed25519 -f .\practica12_ed25519
```

En OpenStack importo `practica12_ed25519.pub`, arranco una instancia Ubuntu con esa clave y le asocio una IP flotante. En su grupo de seguridad permito TCP 22, 80 y 443 desde mi IP. Si quiero hacer `ping`, habilito también ICMP. En PowerShell cambio `IP_SERVIDOR` por la IP flotante y me conecto con el archivo sin extensión `.pub`.

```powershell
ssh -i .\practica12_ed25519 ubuntu@IP_SERVIDOR
```

En mis pruebas reutilicé EC2. Para esa máquina uso su IP pública y `ssh -i .\vockey.pem ubuntu@IP_SERVIDOR` o, si tengo el alias configurado, `ssh Pactica1`. A partir de aquí, los bloques de Bash van en **Ubuntu**.

## 2. Descargar el repositorio y comprobar LAMP

Descargo la práctica. Si ya la tengo en `~/Practica1.2-Despliegue`, entro con `cd`.

```bash
sudo apt update
sudo apt install -y git curl nano
git clone https://github.com/Nasvil-exp/Practica1.2-Despliegue.git ~/Practica1.2-Despliegue
cd ~/Practica1.2-Despliegue
```

**Solo en una máquina sin LAMP**, instalo Apache, PHP y MySQL con el script de la práctica anterior. Si ya tengo LAMP, paso al bloque de comprobación.

```bash
cd ~/Practica1.2-Despliegue/scripts
chmod +x install_lamp.sh
sudo ./install_lamp.sh
cd ..
```

```bash
systemctl is-active apache2 mysql
php -v
```

## 3. Descargar la aplicación y preparar MySQL

La aplicación del enunciado y su SQL van en `/tmp/iaw-practica-lamp`. Si el repositorio ya está descargado ahí, el bloque lo reutiliza.

```bash
if [ ! -d /tmp/iaw-practica-lamp/.git ]; then
  git clone https://github.com/josejuansanchez/iaw-practica-lamp.git /tmp/iaw-practica-lamp
fi
sudo mysql
```

Cuando aparezca **`mysql>`**, pego el bloque SQL. Cambio `PON_CLAVE_MYSQL` por una contraseña larga con letras y números y guardo ese valor para `config.php`. Si ese usuario ya existe, reutilizo su contraseña. `EXIT;` me devuelve a Ubuntu.

```sql
CREATE DATABASE IF NOT EXISTS lamp_db CHARACTER SET utf8mb4;
CREATE USER IF NOT EXISTS 'lamp_app'@'localhost' IDENTIFIED BY 'PON_CLAVE_MYSQL';
GRANT SELECT, INSERT, UPDATE, DELETE ON lamp_db.* TO 'lamp_app'@'localhost';
EXIT;
```

En Ubuntu importo la tabla. Si `users` ya existe de una instalación anterior, salto la primera línea. El segundo comando prueba el acceso como `lamp_app` y me pide su contraseña.

```bash
sudo mysql lamp_db < /tmp/iaw-practica-lamp/db/database.sql
mysql -u lamp_app -p lamp_db -e 'DESCRIBE users;'
```

## 4. Configurar la conexión de PHP

Creo el archivo de configuración si falta y lo abro en `nano`.

```bash
if [ ! -f /var/www/html/config.php ]; then
  sudo install -o root -g www-data -m 640 \
    /tmp/iaw-practica-lamp/src/config.php /var/www/html/config.php
fi
sudo nano /var/www/html/config.php
```

Dentro de **nano**, sustituyo las cuatro líneas `define(...)` por estas. Cambio `PON_CLAVE_MYSQL` por la misma contraseña que usé en MySQL y conservo el resto del PHP. Guardo con **Ctrl+O**, **Enter** y salgo con **Ctrl+X**.

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'lamp_db');
define('DB_USER', 'lamp_app');
define('DB_PASSWORD', 'PON_CLAVE_MYSQL');
```

## 5. Desplegar y comprobar la aplicación

De vuelta en Ubuntu, ejecuto [`deploy.sh`](scripts/deploy.sh). Copia la aplicación, conserva `config.php` y reinicia Apache tras validar su configuración.

```bash
cd ~/Practica1.2-Despliegue
sudo php -l /var/www/html/config.php
chmod +x scripts/deploy.sh
bash -n scripts/deploy.sh
./scripts/deploy.sh
curl -I http://localhost/
```

Espero `200 OK`. En el navegador abro `http://IP_SERVIDOR/` y pruebo a añadir un usuario, verlo en la lista, editarlo y borrarlo. Si PHP muestra un error, consulto `sudo tail -n 30 /var/log/apache2/error.log` en Ubuntu.

[Respuesta HTTP](capturas/Captura7.png) · [Aplicación funcionando](capturas/CapturaWeb.png)

## Entrega en GitHub

Para subir cambios de mi entrega, entro en mi repositorio, reviso el estado y preparo solo los archivos de documentación. Si Git me pide identidad por primera vez, configuro mi nombre y correo con `git config user.name "Tu nombre"` y `git config user.email "tu-correo@example.com"`.

```bash
cd ~/Practica1.2-Despliegue
git status --short
git add -- README.md capturas/
git diff --cached --name-only
git commit -m "Documentar la práctica"
git push origin main
```

En GitHub añado al profesor desde **Settings → Collaborators**.

[Enunciado de la práctica 1.2](https://josejuansanchez.org/daw/practica-01-02/index.html)
