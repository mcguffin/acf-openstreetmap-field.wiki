```
(function($){
    $(document).on('pre-render-map',function( e, map ){
        // @see https://leafletjs.com/reference-1.3.2.html#map-zoomend
        map.on('zoomlevelschange', function( e ){
            // do something when zoom changed ...
        });
    });
})(jQuery);
```