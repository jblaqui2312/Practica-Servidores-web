# Práctica de Servidores Web - Parte 2: Módulos PHP, MySQL y WordPress

En esta sección se han instalado los componentes necesarios para habilitar el soporte de PHP, la base de datos MariaDB y el despliegue del gestor de contenidos WordPress en el dominio `centro.intranet`.

## 1. Instalación de PHP y Extensiones Requeridas
Instalamos PHP junto con los módulos de integración con Apache y MySQL:
```bash
sudo apt install php libapache2-mod-php php-mysql php-cli php-common php-mbstring php-xml php-curl -y
```
![Captura de la versión de PHP](https://github.com/user-attachments/assets/61a4e968-1dee-479d-b894-723052f7b2f0)

## 2. Instalación y Configuración de MariaDB
Instalamos el servidor de bases de datos y lo configuramos para que arranque automáticamente:
```bash
sudo apt install mariadb-server mariadb-client -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
```
![Captura](<img width="1182" height="278" alt="image" src="https://github.com/user-attachments/assets/5212eabc-1cf4-4463-b0d3-7dace7ff501c" />
)
![Captura](<img width="930" height="108" alt="image" src="https://github.com/user-attachments/assets/1676b035-e17c-4cf4-a9a4-0c00379616fd" />
)


Creamos la base de datos dedicada a WordPress y un usuario con privilegios exclusivos:
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'tu_contraseña';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wordpress_user'@'localhost';
FLUSH PRIVILEGES;
```
![Captura de la creación de la base de datos en MySQL]()

## 3. Despliegue de WordPress
Descargamos el paquete oficial de WordPress, lo descomprimimos y lo movemos al directorio raíz del Virtual Host (`/var/www/centro`):
```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo cp -r wordpress/* /var/www/centro/
```
![Captura]()

Asignamos los permisos correctos al usuario del servidor web (`www-data`):
```bash
sudo chown -R www-data:www-data /var/www/centro
sudo chmod -R 755 /var/www/centro
```
![Captura]()

## 4. Configuración de Conexión (`wp-config.php`)
Copiamos el archivo de configuración de ejemplo y establecemos los parámetros de conexión con MariaDB:
```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wordpress_user' );
define( 'DB_PASSWORD', 'tu_contraseña' );
define( 'DB_HOST', 'localhost' );
```
![Captura del asistente de instalación web de WordPress en centro.intranet]()
