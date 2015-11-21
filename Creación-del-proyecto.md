De igual manera que hicimos en el tutorial de [4fun-server](https://github.com/davidmogar/4fun-server), antes de comenzar a escribir los ficheros de los clientes, necesitaremos preparar nuestro equipo para que estos funcionen correctamente. En esta ocasión necesitaremos hacer uso de un servidor web que sirva los dos clientes que desarrollaremos.

## Apache y virtualhost
![Ubuntu logo](http://davidmogar.leakedbits.com/uploads/github/4fun/wiki/ubuntu.png)

El servidor web que hemos seleccionado es [Apache](http://httpd.apache.org/), el más extendido en entornos Linux. Su instalación desde [Ubuntu Server](http://www.ubuntu.com/download/server) se limita a ejecutar los siguientes comandos de manera ordenada:

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install apache2
```

Una vez instalado, crearemos un nuevo virtualhost para poder ejecutar el proyecto como un sitio a parte del principal. Deberemos ejecutar el siguiente comando, lo cual abrirá una ventana de edición en la que definiremos las directivas necesarias:
```
$ sudo vim /etc/apache2/sites-available/4fun.conf
```
Nótese que nosotros hacemos uso del editor [vim](http://www.vim.org/), pero cualquier otro editor ([nano](http://www.nano-editor.org/), [emacs](http://www.gnu.org/software/emacs/), etc.) podría ser usado para crear el fichero. Tras abrirse el editor, introduciremos las siguientes lineas:
``` conf
<VirtualHost *:8888>
  DocumentRoot /var/www/4fun/htdocs

  Header set Access-Control-Allow-Origin "*"

  ErrorLog /var/www/4fun/logs/error.log
  CustomLog /var/www/4fun/logs/access.log combined
</VirtualHost>
```

En este caso estamos definiendo que el puerto en el cual desplegaremos el sitio será el `8888` y que la raíz del mismo se encontrará en la ruta `/var/www/4fun/htdocs`. También incluimos una directiva `Header` la cual permitirá hacer peticiones a un servidor que se encuentre en la misma máquina en la que se encuentra el cliente y, finalmente, dos directivas para establecer las rutas de los ficheros de _log_.

Guardaremos el fichero y, seguidamente, editaremos el fichero `ports.conf`, en el cual deberemos asegurarnos de que tenemos una línea que fuerce a Apache a escuchar peticiones en el puerto 8888. El comando de edición y un ejemplo del contenido del fichero se pueden ver a continuación:
```
$ sudo vim /etc/apache2/ports.conf
```

``` conf
Listen 80
Listen 8888

<IfModule ssl_module>
  Listen 443
</IfModule>

<IfModule mod_gnutls.c>
  Listen 443
</IfModule>
```

## Estructura del proyecto
Como comentamos anteriormente, dispondremos de un sitio web para cada uno de los dos clientes que desarrollaremos. Los siguientes comandos crearán los directorios necesarios y dará permisos a nuestro usuario. Recordad modificar el texto `[USUARIO]` con el nombre de vuestro usuario:

```
$ sudo mkdir /var/www/4fun
$ sudo chown [USUARIO]:[USUARIO] /var/www/4fun
$ cd /var/www/4fun && mkdir htdocs logs
$ cd htdocs && mkdir client panel
$ mkdir client/css client/js
$ mkdir panel/assets panel/css panel/js
```

Tras ejecutar los comandos, tendremos una estructura como la siguiente:
```
/var/www
|-- 4fun
    |-- htdocs
    |   |-- client
    |   |   |-- css
    |   |   `-- js
    |   `-- panel
    |       |-- assets
    |       |-- css
    |       `-- js
    `-- logs
```


Con esto hecho, solamente nos restará activar el módulo `headers`, habilitar el sitio que acabamos de definir y reiniciar el servidor Apache:
```
$ sudo a2enmod headers
$ sudo a2ensite 4fun
$ sudo service apache2 restart
```