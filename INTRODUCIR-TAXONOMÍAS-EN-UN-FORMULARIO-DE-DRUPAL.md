Introducir taxonomías en un formulario

https://www.drupal8.ovh/en/tutoriels/370/taxonomy-form-autocomplete-create-taxonomy-term-field-fapi

$form['tagtest'] = [
  '#type' => 'entity_autocomplete',
  '#target_type' => 'taxonomy_term',
  '#title' => 'Taxonomy Term',
];
Field with default value

Example : Default TID = 1
$form['tagtest'] = [
  '#type' => 'entity_autocomplete',
  '#target_type' => 'taxonomy_term',
  '#title' => 'Taxonomy Term',
  '#default_value' => \Drupal\taxonomy\Entity\Term::load(1),
];


$tag_terms = \Drupal::entityManager()->getStorage('taxonomy_term')->loadTree('tags');
$tags = array();
foreach ($tag_terms as $tag_term) {
    $tags[$tag_term->tid] = $tag_term->name;
}

$form['custom_tags'] = array(
  '#type' => 'select',
  '#options' => $tags,
  '#title' => $this->t('Preffered Tags'),
  '#default_value' => $this->store->get('custom_tags') ? $this->store->get('custom_tags') : '',
);

