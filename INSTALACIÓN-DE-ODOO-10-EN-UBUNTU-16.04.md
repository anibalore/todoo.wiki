# 1) Actualizando el sistema
`apt-get update` 

# 2) Creando el usuario propio para ejecutar Odoo Server
`adduser --system --home=/opt/odoo --group odoo`

# 3) Instalando y configurando Postgresql
`apt-get install postgresql postgresql-server-dev-9.5`

En nuestra consola o terminal iniciamos sesión en Postgresql:

`su - postgres`

Creamos el usuario odoo en PostgreSql y le asignamos un password, este usuario y clave debemos tenerlo presente ya que lo usaremos para la configuración de OdooERP con Postgresql.

`createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo`

Ingresamos la clave solicitada:

> Enter password for new role: ********

> Enter it again: ********

Finalizamos la sesión de postgres en nuestra consola o terminal

`exit`

# 4) Descargamos Odoo 10
Nos vamos a la ruta:

`cd /opt/odoo/`

Descargado Odoo 10

`wget https://github.com/odoo/odoo/archive/10.0.zip`

`apt-get install unzip`

`unzip 10.0.zip `

Renombramos la carpeta odoo-10.0 a server

`mv odoo-10.0 server`

Damos permiso al usuario creado en el paso 2: **odoo**, para que sea usuario propietario de la carpeta **server**:

`chown -R odoo: server`

# 5) Instalación de librerías de python  para instalar las dependencias de Odoo Server

`apt-get install python-pip libcups2-dev python-ldap libxml2-dev libxslt-dev node-less libsasl2-dev libldap2-dev`

En algunas ocasiones es bueno actualizamos pip

`pip install --upgrade pip`

Instalando las dependencias de Odoo Server con pip

`pip install -r server/requirements.txt`


# 6) Creando un directorio para almacenar el archivo de logs

`mkdir /var/log/odoo/`

`chown odoo:root /var/log/odoo`

# 7) Configurando Odoo Server

Creando el archivo de configuración de Odoo Server y le damos los permisos respectivos:

`mkdir /etc/odoo`

`cp /opt/odoo/server/debian/odoo.conf /etc/odoo/odoo.conf`

`chown odoo: /etc/odoo/odoo.conf`

`chmod 640 /etc/odoo/odoo.conf`

Editamos el archivo odoo.conf:

`nano /etc/odoo/odoo.conf`

Modificamos y/o agregamos lo siguiente a:

`db_user = odoo`

`db_password = CLAVE DEL USUARIO  ODOO DEL DB CREADO EN EL PASO 3`

`addons_path = /opt/odoo/server/addons`

`logfile = /var/log/odoo/odoo-server.log`

Presionamos Ctrl + O para guardar y enter , luego Ctrl + X para salir.

# 8) Script de inicio automático de Odoo-Server en Ubuntu 16

Creando el script de inicio y dando los permisos respectivos:

`cp /opt/odoo/server/debian/init /etc/init.d/odoo`

`chmod 755 /etc/init.d/odoo`

`chown root: /etc/init.d/odoo`

Editamos el archivo:

`nano /etc/init.d/odoo`

Modificamos los siguientes valores a:

`DAEMON=/opt/odoo/server/odoo-bin`

Guardamos Ctrl + O y enter, para salir Ctrl + X.

Haciendo que Odoo Server se inicie automáticamente cuando reiniciemos nuestro servidor:

`update-rc.d odoo defaults`

Iniciamos el servicio de Odoo:

`/etc/init.d/odoo start`

Ingresando via web

> `http://IP_or_dominio.com:8069`

Viendo el log de Odoo:

`tail -f /var/log/odoo/odoo-server.log`



