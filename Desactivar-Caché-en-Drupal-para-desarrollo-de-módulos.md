Para el tema de preparar el drupal para un posible desarrollo y desactivar la cache del drupal hay que seguir los siguientes pasos:

Copia el archivo 'sites/example.settings.local.php' y renómbralo a  'sites/default/settings.local.php'
Cambia las siguientes líneas en  'settings.local.php' asignándo su valor a TRUE

` $config['system.performance']['css']['preprocess'] = FALSE;`

 `$config['system.performance']['js']['preprocess'] = FALSE;`

Descomenta estas líneas en 'settings.local.php'  para desactivar las caché de renderizado y la caché dinámica de páginas

` if (file_exists(__DIR__ . '/settings.local.php')) { `

	`include __DIR__ . '/settings.local.php'; `

 `}`

Por último, edita el archivo 'development.services.yml' situado en el directorio 'sites' y añade las siguientes líneas para desactivar la caché de twig:

`parameters:   `
	`twig.config:     `

	`debug: true     `

	`auto_reload: true     `

	`cache: false`