--------------------ACCEDER AL SERVIDOR HERACLES POR CONSOLA---------------------

Lo mejor es situarse en la carpeta que vamso a trabajar porque sino luego vamo a ternr que movernos con el ftp entre las carpetas.

Conexión a Heracles con sftp por la consola de linux:

$ sftp SERVIDOR\\9drobledo@servidor-dx
contraseña:

-----------------------------ABRIMOS LA CONEXIÓN---------------------------------------
Pasos:

Paso 1:

Abrimos una conexión con un sistema remoto mediante el comando sftp.
$ sftp SERVIDOR\\9drobledo@servidor-dx
contraseña:

Paso 2:

Para cerrar la conexión
sftp> bye

Cómo copiar archivos de un sistema remoto (sftp)

---------------------------Cómo copiar archivos de un sistema remoto (sftp)-------------

Paso 1. Establecemos una conexión sftp.

Paso 2. Cambiar a un directorio del sistema local en el que deseemos copiar los archivos
sftp> lcd srv/www/vhost/docroot/

Paso 3. Nos aseguramos de tener permiso para los archivos de origen
sftp> ls -l

Paso 4. Para copiar un archivo utilizamos el comenado get. Es posible utilizar metacaracteres con el comando get.
sftp> get -R filename
get -R formulario_node_unistep

Paso 5. Cerrar la conexión sftp.
sftp> bye

---------------------------Cómo copiar archivos en un sistema remoto (sftp)--------------

Paso 1. Cambie al directorio de origen en el sistema local. El directorio desde el que escribe el comando sftp es el directorio de trabajo local y, por tanto, el directorio de origen para esta operación.

Paso 2. Establecer una conexión sftp
Paso 3. Podemos cambiar al directorio de destino.
sftp> cd target-directory
Paso 4. Nos aseguramos de tener permiso de escritura en el directorio de destino.
sftp> ls -l target-directory
Paso 5. Si deseamos copiar un solo archivo, utiizamos el camando put. 
sftp> put filename
Paso 6. Cerramos la conexión.

---------------------------COMANDOS ESENCIALES DEL (SFTP)------------------------

sftp remote-system      -      Establece una conexión sftp con un sistema remoto. Para obtener instrucciones, consulte Cómo abrir y cerrar una conexión sftp con un sistema remoto.
sftp remote-system:file -       Copia el archivo designado (file) desde el sistema remoto (remote-system).
bye        -      Sale de la sesión sftp.
help       -      Muestra todos los comandos sftp.
ls         -      Muestra los contenidos del directorio de trabajo remoto.
lls        -      Muestra el contenido del directorio de trabajo local.
pwd        -      Muestra el nombre del directorio de trabajo remoto.
cd         -      Cambia el directorio de trabajo remoto.
lcd        -      Cambia el directorio de trabajo local.
mkdir      -      Crea un directorio en el sistema remoto.
rmdir      -      suprime un directorio en el sistema remoto.
get        -      Copia un archivo del directorio de trabajo remoto al directorio de trabajo local.
put        -      Copia un archivo del directorio de trabajo local al directorio de trabajo remoto.

delete     -      Suprime un archivo del directorio de trabajo remoto.
-----------------------------------------------------------------------------------------
ls [-1aflnrSt] [path]

    Displays remote directory listing of either path or current directory if path is not specified. path can contain wildcards.

    The ls supports the following options:

    –a        Lists files beginning with a dot (.).
    –f        Does not sort the listing. The default sort order is lexicographical.
    –l        Displays additional details including permissions and ownership information.
    –n        Produces a long listing with user and group information presented numerically.
    –r        Reverses the sort order of the listing.
    –S        Sorts the listing by file size.
    –t        Sorts the listing by last modification time.
    –1        Produces single column output.

