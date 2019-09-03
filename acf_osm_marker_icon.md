Example
-------
Should return the arguments passed to [`L.icon`](https://leafletjs.com/reference-1.5.0.html#icon).

```php
add_filter('acf_osm_marker_icon', function( $icon ) {
    return array(
        'iconUrl'     => 'http://example.com/img/map-marker.svg',
        'iconSize'    => [ 40, 60 ],
        'iconAnchor'  => [ 20, 50 ],
    );
});
```

Anchor position is relative to the top left corner:

![Icon Geometry](https://user-images.githubusercontent.com/402988/64158715-448c1680-ce39-11e9-9104-d3277089801e.png)

