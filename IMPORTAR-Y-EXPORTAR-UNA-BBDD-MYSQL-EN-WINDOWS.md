# MANUAL SQL CON MSDOS.

## EXPORTAR BASE DE DATOS.

utilizamos el comando mysqldump.

Primero nos situamos en el directorio donde tengo el mysql. Por ejemplo.

`c:\xampp\mysql\bin\mysqldump --opt --user root db3089074_dircaibea > copiaseguridad_db3089074.sql`

La copia de la base de datos nos aparece en el directorio bin del mysql.

En el caso que queramos ignorar alguna tabla en la copia de seguridad por ejemplo en la base de datos de dircaibea genera una table de cache que hay que ignorarla. El comanod quedaría de la siguiente manera.

`c:\xampp\mysql\bin\mysqldump --opt --user root --ignore-table=db3089074_dircaibea.cache db3089074_dircaibea > copiaseguridad_db3089074.sql`

## IMPORTAR BASE DE DATOS.

Arrancamos en la consolo de msdos y entramos dentro de mysql

`c:\Users\drm107h> cd c:\xampp\mysql\bin`
`c:\xampp\mysql\bin`
`Iniciamos la consolo de mysql, para ello tenemos que introducir el comando mysql y tambien el usuario y la contraseña.`
`c:\xampp\mysql\bin>mysql -u root -p  `
`Nos pide la confirmación del password.`
`la confirmamos y ya estamos dentro de la consola de Mysql.`

mysql> 

ahora tenemos que elegir la base de datos que vamos a utilizar para importar los datos.

Si no lo sabemos como se llama la base de datos podemos utilizar el comando show.
Ej: show databases;
Nos metemos dentro de la base de datos a la que vamos a importar los datos con el comando use.
use db3089074_dircaibea;

Ahora tenemos que importar la copia de seguridad

SOURCE c:\xampp\htdocs\my_directorio\sql\db3089074.sql

SOURCE c:\TRABAJO\ojs\my_directorio\Dump20161115.sql

SOURCE C:\xampp\htdocs\my_directorio\bbdd\boulderzvodrupal.sql

// otra manera:
$ mysql -u root -p boulderzvodrupal < bzalcala.sql



