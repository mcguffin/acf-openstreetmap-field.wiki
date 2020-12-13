Fires before a markers are created.  
Use it to manipulate marker options or to prevent marker creation generally.

```javascript
(function($){
    $(document).on( 'acf-osm-map-create-markers', function( e ) {
        // Map and marker data is stored in e.detail
        var map = e.detail.map;
        var markersData = e.detail.markerData
        // don't create this marker
        if ( something_is_wrong_with( [ map, markersData ] ) ) {
            e.preventDefault();
        }

        // manipulate marker configuration.
        // @see https://leafletjs.com/reference-1.3.4.html#marker-option
        e.detail.markerOptions.opacity = 0.5;

    });
})(jQuery)
```

