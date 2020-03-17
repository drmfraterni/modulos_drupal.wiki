ACTIVAR MODO DESARROLLO DE DRUPAL EN LOCAL.
https://www.drupal.org/docs/8/theming/twig/debugging-twig-templates

1. Activar el archivo setting.local.php

	Renombrar  /sites/settings.example.local.php -> /sites/default/settings.local.php
	Descomentar la siguiente linea: 

		# if (file_exists(__DIR__ . ‘/settings.local.php’)) {
		# include __DIR__ . ‘/settings.local.php’;
		# }

2. Deshabilitar la Cache

	En el archivo sites/default/settings.local.php file, descomentar las siguientes líneas.
	$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.yml';
        $settings['cache']['bins']['render'] = 'cache.backend.null';
        $settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null'; 


3. Deshabilitar el Cache de Twig y activar el Twig Debugging

	Tenemos que habilitar para en sites/default/services.yml
	Si no exite services.yml copiamos el default.services.yml lo renombramos a services.yml 
	Cambiar dentro de services.yml los siguientes parámetros:
		parameters:
		twig.config:
		debug: true
		auto_reload: true
		cache: false	
	