// CREAMOS UN NUEVO NODO

    $node = Node::create([
      'type' => 'pills_subscriber',
      'title' => $title,
      'field_apellidos' => $field_apellidos,
      'field_cod_subscriptions' => $field_cod_subscriptions,
      'field_sus_email' => $field_sus_email,
      'field_fecha_de_inscripcion' => $fechaActual,
      'field_status'=>0,
      'uid' => 0,
    ]);

     $node->save();
     // recuperar el nodo salvado
     $nid = $node->id();
     $title = $nid ->title;
     
     //sabiendo el id de nodo podemos cargarlos en cualquier momento
     $node = node_load($nid); // $nid contains the node id
     $title = $node->title;


// OTRA MANERA DE CREAR NODO

`$node = Node::create ( array (`
      `'type' => 'noticia',`
      `'title' => $titulo,`
      `'body' => $data [6],`
      `'langcode' => 'es',`
      `'uid' => '1',`
      `'status' => 1,`
      `'field_news_date' => date ( 'Y-m-d', strtotime ( $data [3] ) ),`
      `'field_author' => $autor,`
      `'field_news_category' => $categorias [$data [16]],`
      `'field_links' => $enlace,`
      `'field_images_gallery' => $imgs `
    `) );`