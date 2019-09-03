https://www.drupal.org/docs/develop/local-server-setup/windows-development-environment/quick-install-drupal-with-xampp-on

1. Instalar XAMPP en windows.
2. Crear la base de datos.
3. Cambiar los valores de php.ini de Xampp para que Drupal corra bien en el servidor local.
	Copia de serguridad del php. ini C:\xampp\php\php.ini by copying it to C:\xampp\php\php.ini.ORIGINAL or some other name you can remember.
	Cambiar la siguientes lineas de in C:\ampp\php\php.ini:

		max_execution_time = 600
		max_input_time = 600
		memory_limit = 512M
		post_max_size = 64M
		upload_max_filesize = 64M
		mysql.connect_timeout = 600
	Si estamos manejando el Drupal 8 tenemos que cambiar la siguiente configuración:
		extension=php_fileinfo.dll
	
	Copia de Seguridad para my.ini C:\xampp\mysql\bin\my.ini by copying it to C:\xampp\mysql\bin\my.ini.ORIGINAL or some other name you can remember.
	Cambiar las siguientes linea de para php.ini C:\xampp\mysql\bin\my.ini:
		max_allowed_packet = 64M
		innodb_flush_log_at_trx_commit = 2

IMPORTANTE!!! Restaurar el apache y mysql para que los cambios tengan efecto.

https://www.drupal.org/docs/develop/local-server-setup/windows-development-environment/configuring-xampp-on-windows

CREAR UN HOST VIRTUAL EN WINDOWS.

/xampp/apache/conf/extra/httpd-vhost.conf
	
//------------------------------------------//
	NameVirtualHost 127.0.0.1:80

	<VirtualHost 127.0.0.1:80>
  	DocumentRoot "C:/xampp/htdocs/"
  	ServerName localhost
	</VirtualHost>
//----------------------------------------//


Lo anterior solo debe agregarse una vez y no necesita cambiar ningún detalle a lo anterior.
Sin embargo, el siguiente paso debe llevarse a cabo para cada sitio. Copie el código a continuación y agréguelo al final del archivo.

//--------------------------------//

	<VirtualHost example.local>
  	DocumentRoot "C:/path/to/your/site"
  	ServerName example.local

  	CustomLog "C:/path/to/your/site/logs/example.local.access.log" combined
  	ErrorLog "C:/path/to/your/site/logs/example.local.error.log"

  	<Directory "C:/path/to/your/site">
    	Options Indexes FollowSymLinks
    	AllowOverride All
    	Order allow,deny
    	Allow from all
  	</Directory>
	</VirtualHost>