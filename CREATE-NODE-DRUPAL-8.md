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
$nid = $node->id();