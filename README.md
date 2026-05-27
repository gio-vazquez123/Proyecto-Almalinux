# Tecnológico de Estudios Superiores del Oriente del Estado de México

## Reporte : Compilación y Configuración de Servidores Web Dedicados

* **Carrera:** Ingeniería en Sistemas Computacionales
* **Materia:** Administración de Servidores
1.  Mendoza Mendoza Ilian Abigail
2.  Herrera Vazquez Giovanny Manuel

* **Profesor:** Gustavo Moises Romero Gonzalez
* **Fecha:** 25 Mayo 2026

---

## 1. Objetivo General
Gestión de Origen: Compilar el servidor NGINX y el motor PHP 8.4 desde sus archivos fuente, asegurando una instalación limpia bajo un directorio único de trabajo.

Integración Especializada: Habilitar librerías críticas de procesamiento multimedia y localización (GD, WebP, Intl) durante la etapa de compilación.

Optimización de I/O: Desplazar la comunicación entre el servidor web y el procesador de scripts hacia Sockets UNIX para evitar latencias de red en el stack TCP/IP.

Persistencia de Servicio: Integrar ambos componentes en SystemD, garantizando que el entorno esté disponible automáticamente tras cada arranque del sistema operativo.

Aseguramiento de Operatividad: Gestionar las políticas de seguridad de SELinux para permitir la ejecución de procesos compilados externamente, garantizando la estabilidad del entorno.
---

## 3. Desarrollo del Proyecto

### A. Preparación de Dependencias del Sistema
Se efectuó la adecuación del sistema base mediante la instalación de las herramientas de compilación y las librerías necesarias para el soporte de las aplicaciones:
```bash
sudo dnf update -y
sudo dnf groupinstall "Development Tools" -y
sudo dnf install -y epel-release wget pcre-devel pcre2-devel zlib-devel openssl-devel \
    libxml2-devel sqlite-devel libpng-devel libjpeg-turbo-devel freetype-devel \
    libwebp-devel libcurl-devel libffi-devel libicu-devel systemd-devel oniguruma-devel
```
Se procedió a la creación de los usuarios de sistema destinados a la ejecución aislada de los servicios:
```bash
sudo groupadd nginx
sudo useradd -g nginx -s /sbin/nologin -r nginx
sudo useradd -g nginx -s /sbin/nologin -r php
```
Se realizó la descarga del código fuente de NGINX, asignando el directorio de instalación definido y ejecutando el proceso de compilación:
```bash
cd /usr/src
sudo wget [http://nginx.org/download/nginx-1.26.0.tar.gz](http://nginx.org/download/nginx-1.26.0.tar.gz)
sudo tar -xzvf nginx-1.26.0.tar.gz
cd nginx-1.26.0
sudo ./configure \
    --prefix=/srv/nginx \
    --user=nginx \
    --group=nginx \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-threads \
    --with-file-aio
sudo make && sudo make install
```
Se completó la compilación de NGINX 1.26.0 con módulos de SSL y Threading. Posteriormente, se integró PHP 8.4.1 incorporando las extensiones requeridas para el entorno:
```bash
cd /usr/src
sudo wget [https://www.php.net/distributions/php-8.4.1.tar.gz](https://www.php.net/distributions/php-8.4.1.tar.gz)
sudo tar -xzvf php-8.4.1.tar.gz
cd php-8.4.1
sudo ./configure \
    --prefix=/srv/nginx \
    --mandir=/srv/nginx/man \
    --enable-fpm \
    --with-fpm-user=php \
    --with-fpm-group=nginx \
    --with-mysqli \
    --with-pdo-mysql \
    --with-openssl \
    --with-zlib \
    --with-curl \
    --enable-gd \
    --with-jpeg \
    --with-webp \
    --with-freetype \
    --enable-intl \
    --enable-mbstring \
    --enable-soap \
    --enable-calendar
sudo make -j4 && sudo make install
```
Se ajustó la configuración del archivo /srv/nginx/etc/php-fpm.d/www.conf para establecer la comunicación mediante sockets:
```bash
[www]
user = php
group = nginx
listen = /tmp/php84.sock
listen.owner = php
listen.group = nginx
listen.mode = 0660
pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
```
En el archivo /srv/nginx/conf/nginx.conf, se especificó la directiva para la interpretación de scripts PHP mediante el descriptor del socket UNIX:
```bash
location ~ \.php$ {
    fastcgi_pass   unix:/tmp/php84.sock;
    fastcgi_index  index.php;
    fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include        fastcgi_params;
}
```
Se definieron los scripts de control de servicio mediante archivos de unidad (Unit Files) en /etc/systemd/system/ para nginx.service y php-fpm8.4.service.

Tras detectar una incidencia de ejecución (status=203/EXEC) al reiniciar, se determinó que las políticas de seguridad de SELinux impedían la operatividad. Como resolución, se ajustó el estado de SELinux a modo permisivo en el archivo /etc/selinux/config:
```bash
SELINUX=permissive
```
Finalmente, se aplicaron los cambios en los demonios del sistema y se habilitó el inicio automático de los servicios:
```bash
sudo systemctl daemon-reload
sudo systemctl enable nginx.service php-fpm8.4.service
sudo systemctl start php-fpm8.4.service nginx.service
```

Aquí tienes una versión más sencilla y clara de tu conclusión, manteniendo los puntos clave pero con un lenguaje más directo:

### 4. Conclusiones

La implementación de NGINX y PHP mediante la compilación de sus fuentes originales nos brindó un dominio técnico superior sobre la arquitectura del servidor, permitiendo una optimización a medida al integrar exclusivamente las librerías necesarias. La transición hacia el uso de Sockets UNIX para la comunicación entre el servidor web y el procesador de scripts resultó en una reducción significativa de la latencia, optimizando el flujo de datos a nivel interno del sistema. Asimismo, el proyecto reforzó nuestra capacidad de diagnóstico en entornos Linux; en particular, la gestión de SELinux nos permitió comprender el equilibrio necesario entre las políticas de seguridad estrictas y la operatividad de servicios compilados de forma personalizada.

# 5. Bibliografía 
AlmaLinux OS Foundation. (2025). AlmaLinux OS 9 Deployment and Configuration Guide. AlmaLinux Docs. https://docs.almalinux.org/

The Nginx Organization. (2026). Nginx Documentation: Core installation from sources. Nginx Enterprise. https://nginx.org/en/docs/install.html

The PHP Group. (2026). PHP Manual: FastCGI Process Manager (FPM) Configuration. PHP Documentation. https://www.php.net/manual/en/install.fpm.configuration.php
