# Para INTRODUCIR UN BOTÓN que nos lleve a una página y que podamos pasarle una variable id.

`  use Drupal\Core\Url;`
  `use Drupal\Core\Link;`

  `$url = Url::fromRoute('entity.node.edit_form', array('node' => NID));`
  `$project_link = Link::fromTextAndUrl(t('Open Project'), $url);`
  `$project_link = $project_link->toRenderable();`

  // If you need some attributes.
  $project_link['#attributes'] = array('class' => array('button', 'button-action', 'button--primary', 'button--small'));
  print render($project_link);

Ejemplo:

    `$url = Url::fromRoute('form_example.addform');`
    `$project_link = Link::fromTextAndUrl(t('Crear Nuevo Registro'), $url);`
    `$project_link = $project_link->toRenderable();`
    `// If you need some attributes.`
    `$project_link['#attributes'] = array('class' => array('button',`
    `'button--primary', 'button--small'));`

Más información:
    // https://drupal.stackexchange.com/questions/144992/how-do-i-create-a-link

# PAGINACIÓN EN LA VISUALIZACIÓN DE REGISTROS.

$contenido['pager'] = [       
'#type' => 'pager',       
'#weight' => 10,       
];


https://api.drupal.org/api/drupal/core%21includes%21pager.inc/function/pager_default_initialize/8.2.x



# BOTONES INTERNOS PARA OPERAR CON REGISTROS (VER, EDITAR, ELIMINAR)

// Internal path (defined by a route in Drupal 8).
 
 
/* 
use Drupal\Core\Url;
    
$url = Url::fromRoute('book.admin');
    
$internal_link = \Drupal::l(t('Book admin'), $url);
    
*/

EJEMPLO:

`function listar(){`
  `$database=\Drupal::database();`

  `$query = $database->select('datospersonales', 'dp')`
    `->extend('Drupal\Core\Database\Query\PagerSelectExtender')->limit(5);`
  `$query->fields('dp');`

  `// Don't forget to tell the query object how to find the header information.`
  `$result = $query`
    `//->orderByHeader($header)`
    `->execute();`

  `$rows = [];`
  `// Internal path (defined by a route in Drupal 8).`
  `/* use Drupal\Core\Url;`
    `$url = Url::fromRoute('book.admin');`
    `$internal_link = \Drupal::l(t('Book admin'), $url);`
    `*/`

  `global $base_url;`
  `foreach ($result as $row) {`
    `// Normally we would add some nice formatting to our rows`
    `// but for our purpose we are simply going to add our row`
    `// to the array.`
    `$row=(array) $row;`

    `//-------------VER--------------`
    `$url = Url::fromUri($base_url.'/form_example/'.$row['id']);`
    `$ver_link = \Drupal::l(t('Ver'), $url);`
    `$row['ver']=$ver_link;`
    `//-------------EDITAR--------------`
    `$url = Url::fromUri($base_url.'/form_example/'.$row['id'].'/editar');`
    `$editar_link = \Drupal::l(t('Editar'), $url);`
    `$row['editar']=$editar_link;`
    `//-------------ELIMINAR--------------`
    `$url = Url::fromUri($base_url.'/form_example/'.$row['id'].'/delete');`
    `$eliminar_link = \Drupal::l(t('Eliminar'), $url);`
    `$row['eliminar']=$eliminar_link;`

    `$rows[]= $row;`

  `}`

  `return $rows;`

`}`
