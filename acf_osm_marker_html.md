Example
-------
### PHP
```php
add_filter('acf_osm_marker_html', function( $html ){
    return '<div class="my-marker"></div>';
});
```

### CSS
```css
.my-marker::before {
    content:'';
    display:block;
    width:20px;
    height:20px;
    border-radius:10px;
    border:2px solid #f00;
}
```