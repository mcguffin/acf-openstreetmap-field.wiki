Fires before a marker is created.  
Use it to manipulate marker options or to prevent marker creation.

```javascript
(function($){
    $(document).on( 'acf-osm-map-marker-create', function( e ) {
        // Map and marker data is stored in e.detail
        var map = e.detail.map;
        var markerData = e.detail.markerData
        var markerOptions = e.detail.markerOptions
        // don't create this marker
        if ( something_is_wrong_with( e.detail.markerOptions ) ) {
            e.preventDefault();
        }

        // manipulate marker configuration.
        // @see https://leafletjs.com/reference-1.3.4.html#marker-option
        e.detail.markerOptions.opacity = 0.5;

    });
})(jQuery)
```


#### Pre 1.3

```javascript
(function($){
    $(document).on( 'acf-osm-map-marker-create', function( e ) {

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
