Fires before a map is created.


```javascript
(function($){
    $(document).on( 'acf-osm-map-create', function( e ) {
        var mapInit = e.detail.mapInit
        if ( something_is_wrong_with( e.target ) ) {
            // don't create map
            e.preventDefault();
        }
        e.detail.mapInit
    });
})(jQuery)
```
