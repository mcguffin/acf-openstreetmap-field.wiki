Fires before a marker is created.  
Use it to manipulate the marker options or to prevent marker creation.


```javascript
(function($){
    $(document).on( 'acf-osm-map-create', function( e ) {

        // don't create this marker
        if ( something_is_wrong_with( e.markerOptions ) ) {
            e.preventDefault();
        }

        // manipulate marker configuration.
        // @see https://leafletjs.com/reference-1.3.4.html#marker-option
        e.markerOptions.opacity = 0.5;

    });
})(jQuery)
```
