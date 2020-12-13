Fires before a markers are created.  
Use it to manipulate marker options or to prevent marker creation generally.

```javascript
(function($){
    $(document).on( 'acf-osm-map-create-markers', function( e ) {
        // Map and marker data is stored in e.detail
        var map = e.detail.map;
        var mapData = e.detail.mapData
        // don't create this marker
        if ( something_is_wrong_with( [ map, mapData ] ) ) {
            e.preventDefault();
        }
    });
})(jQuery)
```

