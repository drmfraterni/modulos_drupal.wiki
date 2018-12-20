//use Drupal\Core\Datetime\DrupalDateTime;
//use Drupal\Core\Cache\Cache;
use Symfony\Component\HttpFoundation\RedirectResponse;

function alterar_formulario_form_alter(&$form, \Drupal\Core\Form\FormStateInterface $form_state, $form_id) {
  ksm($form);
  //ksm($form_state);
  dpm($form_id);

  if ($form_id=='node_article_edit_form'){

    /*$form['field_tel']['widget']['0']['value']['#placeholder']='Escriba teléfono';
    //$form['field_tel']['widget']['0']['value']['attributes']['#placeholder']='Escriba su numero de telefono';
    $form['field_tel']['widget']['0']['value']['attributes']['class'][]='nuevaclase';
    $form['field_tel']['widget']['0']['value']['attributes']['style']='background-color:red';
    $form['body']['widget']['0']['#placeholder']='Aquí podemos rellenar las incidencias';
    $form['field_tel']['widget']['0']['value']['#description']='campo para el teléfono';
    */
      //CREAMOS UN GRUPO LLAMADO ARTÍCULO
      $form['fieldset_datos_articulos'] = array(
      '#type' => 'fieldset',
      '#title' =>t('Datos del Artículo'),
      );
      //METEMOS LOS CAMPOS TÍTULO Y BODY DENTRO DEL GRUPO QUE HEMOS CREADO
      $form['fieldset_datos_articulos']['title'] = $form['title'];
      $form['fieldset_datos_articulos']['body'] = $form['body'];
      // OCULTAMOS LOS CAMPOS QUE VIENEN POR DEFECTO
      hide($form['title']);
      hide($form['body']);

      //DETALLE VENDEDOR
      $form['vendedor'] = array(
        '#type' => 'details',
        '#title' => t('Vendedor'),
        '#open' => TRUE,

      );
      $form['vendedor']['field_nombre_y_apellido_anuncian']=$form['field_nombre_y_apellido_anuncian'];
      $form['vendedor']['field_correo_anunciante']         =$form['field_correo_anunciante'];
      $form['vendedor']['field_tel']                       =$form['field_tel'];

      hide($form['field_nombre_y_apellido_anuncian']);
      hide($form['field_correo_anunciante']);
      hide($form['field_tel']);

      $form['information'] = array(
        '#type' => 'vertical_tabs',
        '#default_tab' => 'edit-publication',
        '#title' => t('Información'),

      );
      //DETALLE GRUPO 1
      $form['details_grupo1'] = array(
        '#type' => 'details',
        '#title' => t('Grupo 1'),
        '#group' => 'information',
      );

      $form['details_grupo1']['field_tags']  =$form['field_tags'];
      $form['details_grupo1']['field_image'] =$form['field_image'];

      hide($form['field_tags']);
      hide($form['field_image']);

      //DETALLE GRUPO2
      $form['details_grupo2'] = array(
        '#type' => 'details',
        '#title' => t('Grupo 2'),
        '#group' => 'information',
      );

      $form['details_grupo2']['field_paquetes']=$form['field_paquetes'];
      $form['details_grupo2']['field_precio']  =$form['field_precio'];

      hide($form['field_paquetes']);
      hide($form['field_precio']);

      $form['actions']['submit_cancelar'] = array(
      '#type' => 'submit',
      '#value' =>t('Cancelar'),
      '#submit' =>array('Cancelar_ok'),
      'weight'=>13,

      );

  }


}

function Cancelar_ok(){
  drupal_set_message(t('Cambios cancelados'));
  $response = new RedirectResponse(\Drupal::url('<front>'), 302);
  $response->send();
}
