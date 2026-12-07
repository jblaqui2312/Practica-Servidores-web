# Práctica de Servidores Web - Parte 4: AWStats y Segundo Servidor Nginx

En esta última sección se ha implementado el análisis de estadísticas web mediante **AWStats** para el servidor Apache principal, y se ha desplegado un segundo servidor web (**Nginx**) configurado en el puerto **8080** bajo el dominio `servidor2.centro.intranet` con soporte para **PHP** y administración de bases de datos mediante **phpMyAdmin**

---

## 1. Instalación y Configuración de AWStats

### Instalación del paquete
Instalamos AWStats desde los repositorios oficiales:
```bash
sudo apt install awstats -y
```

![Captura](https://github.com/user-attachments/assets/4cf05a58-9a78-44e5-8d67-6a0ce21b7a33)

### Configuración del dominio (`centro.intranet`)
Duplicamos el archivo de configuración base asignándole el nombre de nuestro dominio principal:
```bash
sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf
```

![Captura](https://github.com/user-attachments/assets/dde1c4e2-42b6-4436-9d7f-9b7f12c126e1)

Editamos los parámetros principales en `/etc/awstats/awstats.centro.intranet.conf` para apuntar al registro de accesos de Apache y definir el dominio:
```text
LogFile="/var/log/apache2/centro_access.log"
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 centro.intranet"
```

![Captura](https://github.com/user-attachments/assets/22bc73af-3db8-4575-813a-61e39f6e4948)

### Generación y actualización de estadísticas
Ejecutamos la actualización inicial de datos:
```bash
sudo awstats -update -config=centro.intranet
```
![Captura de la actualización de estadísticas en AWStats](https://github.com/user-attachments/assets/5bc34a75-b342-4f0c-9178-f732159b9f09)

---

## 2. Segundo Servidor Web: Nginx en el Puerto 8080

### Instalación de Nginx y PHP-FPM
Instalamos el servidor web Nginx junto con el gestor de procesos FastCGI para interpretar PHP:
```bash
sudo apt install nginx php-fpm -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

![Captura](https://github.com/user-attachments/assets/40601cc5-c650-46d1-839b-38d762eff3d5)
![Captura](https://github.com/user-attachments/assets/66b17b41-de65-4764-a78a-17297de7c9e4)

## Importante
En caso de no funcionar, deberemos de comprobar si el puerto que usa ya esta ocupado (en este caso por apache2)

1.Comprobar qué proceso ocupa el puerto:Verifica qué programa está usando el puerto 80 ejecutando en tu terminal:
```Bashsudo ss -tulpn | grep :80```

2.Revisar la configuración por defecto de Nginx:A veces Nginx tiene activado un sitio por defecto (default) que intenta usar el puerto 80. Comprueba los archivos en los sitios habilitados de Nginx:
```ls -l /etc/nginx/sites-enabled/```

Si ves un enlace llamado default o default_server, desactívalo con:
```sudo rm /etc/nginx/sites-enabled/default```

3.Verificar el archivo de configuración de servidor2:Abre tu archivo de configuración de Nginx para asegurarte de que solo escucha en el puerto 8080 y no en el 80:
```sudo nano /etc/nginx/sites-available/servidor2```

Asegúrate de que la primera línea de bloque sea exactamente:
```
Nginxserver {
    listen 8080;
    server_name servidor2.centro.intranet;
    ...
}
```

### Resolución local (`/etc/hosts`)
Añadimos el nuevo subdominio `servidor2.centro.intranet` al archivo `/etc/hosts`:
```text
127.0.0.1   centro.intranet departamentos.centro.intranet servidor2.centro.intranet
```

![Captura](https://github.com/user-attachments/assets/85d47c91-88b3-4f6d-a293-e571b254d7f1)

### Configuración del Server Block (Virtual Host en Nginx)
Creamos el directorio raíz `/var/www/servidor2` y definimos el archivo de configuración `/etc/nginx/sites-available/servidor2` escuchando en el puerto **8080**:

![Captura](https://github.com/user-attachments/assets/15c52cf7-f046-4b4b-badc-0ec17905cc1d)

```nginx
server {
    listen 8080;
    server_name servidor2.centro.intranet;

    root /var/www/servidor2;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }
}
```

![Captura](https://github.com/user-attachments/assets/83ed0e39-b1b7-4b7f-9b9d-1de469c92808)

Activamos la configuración, comprobamos la sintaxis y reiniciamos el servicio:
```bash
sudo ln -s /etc/nginx/sites-available/servidor2 /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```
![Captura de comprobación de sintaxis de Nginx](https://github.com/user-attachments/assets/d51dfaaa-1fb7-443e-bad8-2b858c49af00)

---

## 3. Despliegue de PHP y phpMyAdmin

### Verificación de PHP
Creamos un archivo de prueba `info.php` para comprobar que Nginx procesa correctamente código PHP:
```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/servidor2/info.php
```

![Captura](https://github.com/user-attachments/assets/abd4d7af-f9e7-4abe-87fc-01e4c8c4dbbd)

![Captura de phpinfo() ejecutándose en servidor2.centro.intranet:8080](https://github.com/user-attachments/assets/82d37a56-a2de-48b0-993f-b8d26f6502bb)

### Instalación de phpMyAdmin
Descargamos y desplegamos phpMyAdmin dentro del directorio raíz de Nginx para gestionar las bases de datos de MariaDB desde el navegador:
```bash
cd /tmp
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
tar -xzvf phpMyAdmin-latest-all-languages.tar.gz
sudo mv phpMyAdmin-*-all-languages /var/www/servidor2/phpmyadmin
```

![Captura](https://github.com/user-attachments/assets/ff6e339e-a631-4dc3-b02c-1edf066aab3e)
![Captura](https://github.com/user-attachments/assets/e0751c5c-266f-4329-83ce-d252b16b8c81)
![Captura de acceso a phpMyAdmin en http://servidor2.centro.intranet:8080/phpmyadmin](https://github.com/user-attachments/assets/66cc4dcd-877f-483e-a794-7d0b15c13ea2)
