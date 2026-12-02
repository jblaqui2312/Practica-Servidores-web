# Práctica de Servidores Web - Paso 1: Instalación de Apache y Virtual Hosts

En este primer paso se ha instalado el servidor web Apache en la máquina virtual y se han configurado dos dominios virtuales locales mediante el archivo hosts.

## 1. Instalación de Apache
Actualizamos los repositorios e instalamos el paquete `apache2`:
```bash
sudo apt update && sudo apt install apache2 -y
```
![Captura]()

## 2. Configuración de Resolución Local (`/etc/hosts`)
Asociamos los dominios solicitados a la IP local en el archivo de configuración del sistema:
```text
127.0.0.1   centro.intranet departamentos.centro.intranet
```
![Captura del archivo hosts]()

## 3. Creación de Directorios y Páginas de Prueba
Creamos las estructuras de directorios para cada sitio web:
```bash
sudo mkdir -p /var/www/centro
sudo mkdir -p /var/www/departamentos
```
![Captura]()

## 4. Configuración de los Virtual Hosts
Creamos los archivos de configuración en `/etc/apache2/sites-available/`:

- **`centro.conf`**:
```apache
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/centro
    <Directory /var/www/centro>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

- **`departamentos.conf`**:
```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    DocumentRoot /var/www/departamentos
    <Directory /var/www/departamentos>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
![Captura]()

## 5. Activación de Sitios y Comprobación
Habilitamos los Virtual Hosts y reiniciamos el servicio:
```bash
sudo a2ensite centro.conf
sudo a2ensite departamentos.conf
sudo systemctl restart apache2
```
![Captura de Apache funcionando]()
