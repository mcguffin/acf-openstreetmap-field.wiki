Fires before a map gets created.


```javascript
(function($){
    $(document).on( 'acf-osm-map-create', function( e ) {

        if ( something_is_wrong_with( e.target ) ) {
            e.preventDefault();
        }

    });
})(jQuery)
```
