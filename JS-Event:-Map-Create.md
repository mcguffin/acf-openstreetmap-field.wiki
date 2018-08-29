Fires before a map is created.


```javascript
(function($){
    $(document).on( 'acf-osm-map-create', function( e ) {

        if ( something_is_wrong_with( e.target ) ) {
            e.preventDefault();
        }

    });
})(jQuery)
```
