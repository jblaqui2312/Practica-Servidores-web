# Práctica de Servidores Web - Parte 3: Aplicación Python WSGI y Autenticación

En esta sección se ha configurado el soporte para ejecutar aplicaciones Python en el dominio `departamentos.centro.intranet` mediante el módulo WSGI, añadiendo además una capa de seguridad con autenticación básica.

## 1. Instalación del Módulo WSGI
Instalamos el paquete correspondiente para la integración de Python 3 con el servidor Apache:
```bash
sudo apt install libapache2-mod-wsgi-py3 python3-dev -y
```

![Captura](https://github.com/user-attachments/assets/7e29ad92-86fe-4fa8-9cac-24cd31d5ba94)

## 2. Desarrollo de la Aplicación Python y Archivo WSGI
Creamos el script de la aplicación (`app.py`) y el archivo de puente WSGI (`app.wsgi`) en el directorio `/var/www/departamentos`:

![Captura](https://github.com/user-attachments/assets/81f9d90b-b06a-4ac3-aa1c-6867849ffae4)

- **`app.py`**:
```python
def application(environ, start_response):
    status = '200 OK'
    output = b'Hola desde la aplicacion Python WSGI - Departamentos Centro'
    response_headers = [('Content-type', 'text/plain; charset=utf-8'),
                        ('Content-Length', str(len(output)))]
    start_response(status, response_headers)
    return [output]
```

![Captura](https://github.com/user-attachments/assets/6f216c68-9f60-46b0-b762-6d7478f928ba)

- **`app.wsgi`**:

![Captura](https://github.com/user-attachments/assets/44686d27-9cbc-4e3f-9082-46e9c50c32a5)

```python
import sys
sys.path.insert(0, '/var/www/departamentos')
from app import application
```

![Captura](https://github.com/user-attachments/assets/81d0fc75-1596-4394-858e-bab0fe416256)

## 3. Configuración de la Autenticación Básica
Generamos el fichero de contraseñas cifradas y creamos un usuario autorizado (`admin_dep`):
```bash
sudo apt install apache2-utils -y
sudo htpasswd -c /etc/apache2/.htpasswd admin_dep
```
![Captura del comando htpasswd en la terminal](https://github.com/user-attachments/assets/81048157-f4ad-4cec-b0c8-203756599b99)

## 4. Configuración del Virtual Host (`departamentos.conf`)
Actualizamos el archivo de configuración en `/etc/apache2/sites-available/departamentos.conf` para integrar WSGI y restringir el acceso:
```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    DocumentRoot /var/www/departamentos

    WSGIDaemonProcess departamentos python-path=/var/www/departamentos
    WSGIScriptAlias / /var/www/departamentos/app.wsgi

    <Directory /var/www/departamentos>
        WSGIProcessGroup departamentos
        WSGIApplicationGroup %{GLOBAL}

        AuthType Basic
        AuthName "Area Restringida - Departamentos"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
```
![Captura](https://github.com/user-attachments/assets/87bea6b5-c224-468c-a5e4-c1f9e7fd19dd)

![Captura del cuadro de login solicitando credenciales en el navegador](https://github.com/user-attachments/assets/5bdd667e-6bd6-4ec5-bcae-66833bc26607)
![Captura de la aplicación Python funcionando correctamente tras autenticarse](https://github.com/user-attachments/assets/ebf6a1d1-e423-4c0b-80e0-96e4245d59d8)
