# Práctica de Servidores Web - Paso 1: Instalación de Apache y Virtual Hosts

En este primer paso se ha instalado el servidor web Apache en la máquina virtual y se han configurado dos dominios virtuales locales mediante el archivo hosts.

## 1. Instalación de Apache
Actualizamos los repositorios e instalamos el paquete `apache2`:
```bash
sudo apt update && sudo apt install apache2 -y
```
![Captura](https://github.com/user-attachments/assets/9cbf3e06-0d53-4db9-9f20-02de64851eb8)

(Previamente descargamos apache2 con el siguiente comando: sudo apt update && sudo apt install apache2 -y)
## 2. Configuración de Resolución Local (`/etc/hosts`)
Asociamos los dominios solicitados a la IP local en el archivo de configuración del sistema:
```text
127.0.0.1   centro.intranet departamentos.centro.intranet
```
![Captura del archivo hosts](https://github.com/user-attachments/assets/44c8ff34-7c3a-4bb0-8c31-2de004f04993)

## 3. Creación de Directorios y Páginas de Prueba
Creamos las estructuras de directorios para cada sitio web:
```bash
sudo mkdir -p /var/www/centro
sudo mkdir -p /var/www/departamentos
```
![Captura](https://github.com/user-attachments/assets/edee49f5-5dae-4efc-ad6a-5504bc0453dc)
![Captura](https://github.com/user-attachments/assets/ec27d8e0-bfdd-482f-a076-5ed862a1f420)

Crea un archivo index.html sencillo en cada carpeta para comprobar que funcionan luego

![Captura](https://github.com/user-attachments/assets/60fa2811-3633-421d-8ac7-6a47cc87f6c1)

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
![Captura](https://github.com/user-attachments/assets/8f7e46d9-c0b8-478b-960b-203b5eb4fca4)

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
![Captura](https://github.com/user-attachments/assets/d3547e98-7b13-49d6-bf0c-12ac6736d0de)

## 5. Activación de Sitios y Comprobación
Habilitamos los Virtual Hosts y reiniciamos el servicio:
```bash
sudo a2ensite centro.conf
sudo a2ensite departamentos.conf
sudo systemctl restart apache2
```
![Captura de Apache funcionando](https://github.com/user-attachments/assets/e65e3c7a-8af2-42fe-bbc6-62b73ac2c8d8)
