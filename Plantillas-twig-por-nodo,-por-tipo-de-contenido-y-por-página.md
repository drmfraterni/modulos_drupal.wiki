## **¿DONDE LO TENEMOS QUE METER EL HOOK?**

### **File**

core/lib/Drupal/Core/Render/theme.api.php, line 713
    Hooks and documentation related to the theme and render system.

### **Code**

`function hook_theme_suggestions_HOOK_alter(array &$suggestions, array $variables) {
  if (empty($variables['header'])) {
    $suggestions[] = 'hookname__' . 'no_header';
  }`


## SUGERENCIA POR TIPO DE NODO


function themename_theme_suggestions_page_alter(&$suggestions, $variables) {
  //Get current node
  $node = \Drupal::request()->attributes->get('node');

  if ($node) {
    //Node type project && page template
    if ($node->getType()) {
      suggestions[] = 'page__' . 'node__type' . '_' . $node->getType();
    }
  }
}
[MÁS INFORMACIÓN](https://softwinperu.com/blog/agustin-rojas-silva/plantillas-basadas-en-tipos-de-contenidos)

## **SUGERENCIA DE PLANTILLA DE TWIG POR NODO**

function mytheme_theme_suggestions_node_alter(array &$suggestions, array $variables) {
  $product_types = array_keys(grnGetProducts());
  $product_type = $variables['elements']['#node']->getType();
  if ( $variables['elements']['#view_mode'] == 'full' && in_array($product_type, $product_types) ) {
    $suggestions[] = 'node__' . 'products';
  }
}

## **SUGERENCIA DE PLANTILLA DE TWIG POR PÁGINA.**

function mytheme_theme_suggestions_page_alter(array &$suggestions, array $variables) {
  $path_matcher = Drupal::service('path.matcher');
  $suggestion_theme_settings = theme_get_setting('d8_template');
  if ($suggestion_theme_settings != 'default') {
    if ($path_matcher->isFrontPage()) {
      $suggestions[] = $variables['theme_hook_original'] . '__front__d8__' . $suggestion_theme_settings;
    }
    $suggestions[] = $variables['theme_hook_original'] . '__d8__' . $suggestion_theme_settings;
  }
  return $suggestions;
}
[MÁS INFORMACIÓN](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Render%21theme.api.php/function/hook_theme_suggestions_HOOK_alter/8.2.x)
