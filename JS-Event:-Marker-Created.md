Fired after a marker has been created

```javascript
function($){
    $(document).on( 'acf-osm-map-marker-created', function( e ) {
        var marker = e.detail
        // do something with marker
        // @see https://leafletjs.com/reference-1.3.4.html#marker
        marker.setOpacity(0.5)
    });
})(jQuery)
```

#### Pre 1.3.0

```javascript
function($){
    $(document).on( 'acf-osm-map-marker-created', function( e, marker ) {
        // do something with marker
        // @see https://leafletjs.com/reference-1.3.4.html#marker
        marker.setOpacity(0.5)
    });
})(jQuery)
```