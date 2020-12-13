Fires after the leaflet map is created and before layers and markers are added.

```javascript
(function($){
    $(document).on( 'acf-osm-map-init', function( e ){
        var map = e.detail;
        if ( something_is_wrong() ) {
            // don't init map
            e.preventDefault();
        }
        // @see https://leafletjs.com/reference-1.3.2.html#map-zoomend
        map.on('zoomlevelschange', function( e ){
            // do something when zoom changed ...
        });
    });
})(jQuery);
```

#### Pre 1.3

```javascript
(function($){
    $(document).on( 'acf-osm-map-init', function( e, map ){
        if ( something_is_wrong() ) {
            // don't init map
            e.preventDefault();
        }
        // @see https://leafletjs.com/reference-1.3.2.html#map-zoomend
        map.on('zoomlevelschange', function( e ){
            // do something when zoom changed ...
        });
    });
})(jQuery);
```