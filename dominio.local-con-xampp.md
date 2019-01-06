FUENTES: 
* https://manuais.iessanclemente.net/index.php/XAMPP_configuraci%C3%B3n_Servidor_Virtual_www.dominio.local
* https://www.youtube.com/watch?v=cI_1ULqzdx4

# Configuración de fichero hosts

Si queremos configurar nuestro servidor virtual en XAMPP para que siga la misma estructura de clases al estilo www.dominio.local, lo primero que tendremos que hacer es configurar la resolución del nombre www.dominio.local para que cuando el navegador quiera conectarse a ese dominio lo haga a nuestro servidor web local en 127.0.0.1

Para ello en Windows 8.1 tendremos que editar el fichero hosts.

* Accederemos a la carpeta: C:\Windows\System32\drivers\etc
*     Copiaremos el fichero hosts al escritorio y lo editaremos.
*     Añadiremos la siguiente entrada al final del fichero: 127.0.0.1 www.dominio.local
*     Grabamos el fichero y lo pegaremos de nuevo en la carpeta: C:\Windows\System32\drivers\etc sobreescribiendo el actual.

A partir de este momento cuando queramos acceder al www.dominio.local nuestro equipo se conectará a nuestro servidor localhost.
Creación del servidor virtual www.dominio.local en Apache y XAMPP

Lo que nos falta por hacer ahora es que cuando escribamos la url http://www.dominio.local el XAMPP nos muestre el contenido de nuestras páginas web.

    Se recomienda crear una carpeta en \xampp\htdocs\web.
    Copiar a la carpeta web todas nuestras páginas web, EXACTAMENTE con la misma estructura que tenemos en el instituto (contenido de la carpeta web del servidor ispconfig).
    De esta forma si accedemos por http://localhost se mostrará el panel de gestión del XAMPP y si accedemos por http://www.dominio.local tendrá que acceder a la carpeta \xampp\htdocs\web que creamos antes.
    La idea es tener exactamente la misma estructura que tendríamos en nuestro servidor www.dominio.local del instituto.
    A continuación editaremos el fichero httpd-vhosts.conf que se encuentra en la carpeta \xampp\apache\conf\extra\httpd-vhosts.conf
    Añadiremos las siguientes instrucciones al final del fichero adaptando las rutas y letras de unidad a nuestra propia configuración:

NameVirtualHost *:80

<VirtualHost *:80>
	DocumentRoot "E:/xampp/htdocs"
	ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "E:/xampp/htdocs/web"
    ServerName www.veiga.local
    ServerAlias veiga.local
    <Directory "E:/xampp/htdocs/web">
        AllowOverride All
        Require all Granted
        # En versiones anteriores de Apache 2.4 poner estas directivas en lugar de las 2 anteriores.
        # Order allow,deny
        # Allow from all
    </Directory>
</VirtualHost>

7. Grabaremos el fichero y reiniciaremos el servidor Apache desde el XAMPP Control.

8. A partir de este momento ya podremos acceder a nuestras páginas web con la misma configuración de trabajo del instituto sin tener que hacer ningún cambio. 