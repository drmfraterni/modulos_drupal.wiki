        //COMANDOS GENERALES
        $ drush cr                 			para limpiar caché
	$ drush en [módulo]        			para artivar un módulo
	$ drush en muprespa_pruebas			ejemplo de activación de módulos.
	$ drush pm-uninstall [módulo]			para desinstalar un módulo.
	$ drush pm-uninstall muprespa_pruebas		ejemplo de desinstalación de módulos.

	//MÓDULOS
	drush
	$ drush en [module] Ejemplo: drush en migrate_upgrade -> instalar módulo
	$ drush dl [module] -> descargar módulo
	$ drush pml -> LISTAR MÓDULOS
	$ drush pmu [module] -> desinstalar
	$ drush dis -> DESHABILITAR MÓDULO
	$ drush en -> HABILITAR MÓDULO

	//MIGRACIÓN
	
	$ drush migrate-import bz_usuarios
	$ drush migrate-import bz_productos --update
	$ drush ms -> listar todas la migraciones


	