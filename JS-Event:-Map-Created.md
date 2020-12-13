Fires after the map with all markers and layers has been successfully rendered.

```javascript
(function($){
    $(document).on('acf-osm-map-created',function(e){
        let map = e.detail.map
        // do something with map 
        // @see https://leafletjs.com/reference-1.3.2.html#map-setzoom
        map.setZoom(10)
    });
})(jQuery)
```

#### Pre 1.3:

```javascript
(function($){
    $(document).on('acf-osm-map-created',function(e,map){
        // do something with map 
        // @see https://leafletjs.com/reference-1.3.2.html#map-setzoom
        map.setZoom(10)
    });
})(jQuery)
```
