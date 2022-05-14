Theme Overrides allow you to add custom map templates to your theme.

**Add a subdirectory** `osm-maps` to your theme root.  

Place a **template file** like this:

```php
<?php
/**
 * Map Template Name: Not a Map at all
 */

/**
 * @var array $args 
 *   array(
 *     'field' => (array) ACF Field,
 *     'map' => (array) Map Data. @see https://github.com/mcguffin/acf-openstreetmap-field/wiki/Usage#raw-data-structure
 *   )
 */
?><div class="not-a-map">
<h3><?php
printf( 'Non-Map @ %F / %F', $args['map']['lat'], $args['map']['lng'] );
?></h3>
<?php
if ( count( $args['map']['markers'] ) ) {
  ?>
  <p>Markers</p>
  <ol>
  <?php
  foreach ( $args['map']['markers'] as $marker ) {
    ?>
    <li><?php
      printf( '%s @ %F / %F', $marker['label'], $marker['lat'], $marker['lng'] );
    ?></li
    <?php
  }
  ?>
  </ol>
  <?php

} else {
  ?>
  <p>– no markers –</p>
  <?php
}
?>
</div>
<?php
```

Create a new Field Group and add an OpenStreetMap field. The new template will be one of the Return format options:
<img width="862" alt="grafik" src="https://user-images.githubusercontent.com/402988/168423289-e4921ae6-c92b-464a-b220-778646a9ff59.png">

Create a post and add some markers.  
You can use the `[acf]` shortcode to display the map in your post.
<img width="1035" alt="grafik" src="https://user-images.githubusercontent.com/402988/168423849-b0b11add-d980-44cd-8d21-170b17886bec.png">

Enjoy the output!
<img width="689" alt="grafik" src="https://user-images.githubusercontent.com/402988/168423902-326640e7-f7cc-47e9-a61f-a751f139b0d3.png">
