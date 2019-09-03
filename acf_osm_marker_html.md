Example
-------
### PHP
```php
add_filter('acf_osm_marker_html', function( $html ){
    return '<div class="my-marker"></div>';
});
```

### CSS
Draw a small red Circle:
```css
.my-marker {
    display:block;
    width:20px;
    height:20px;
    border-radius:10px;
    border:2px solid #f00;
    margin-top:-4px;
    margin-left:-4px;
}
```
Leaflet marker has a margin top/left of -6px from the map position. We have to subtract another 4px to match the center of the circle with the map position.
