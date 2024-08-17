1. Open your map in mapbox studio.

2. Share<br><img width="417" alt="grafik" src="https://github.com/user-attachments/assets/2ce8e207-4d1b-4f98-b7b3-2c5280b5b860">

3. In the Modal Dialog choose "Developer Resources > Third Party". Make shure 'WMTS' is selected in the dorpdown and copy the URL.<br><img width="488" alt="Bildschirmfoto 2024-08-17 um 09 33 34" src="https://github.com/user-attachments/assets/8e86c4f3-249f-4321-8510-d94f726beea6">

4. Open it in a browser. Find the XML Node named `<ResourceUrl>` and copy the `template` attribute. Value should be something like `https://api.mapbox.com/styles/v1/podpirate/XXXX/tiles/{TileMatrix}/{TileCol}/{TileRow}?access_token=XXXX`

5. Replace strings like this `{TileMatrix}` => `{z}`, `{TileCol}` => `{x}`, `{TileRow}` => `{y}`. 
Result: `https://api.mapbox.com/styles/v1/podpirate/XXXX/tiles/{z}/{x}/{y}?access_token=XXXX`

6. In PHP hook into `acf_osm_leaflet_providers` and add a new leaflet provider:
```php
add_filter('acf_osm_leaflet_providers', function( $providers ) {
    $providers['MyMapbox'] = [
        'url' => 'https://api.mapbox.com/styles/v1/podpirate/XXXX/tiles/{z}/{x}/{y}?access_token=XXXX', // <== The result from step 5
        'options' => [
            'attribution' => '&copy; <a href="https://www.mapbox.com/about/maps/" target="_blank">Mapbox</a> {attribution.OpenStreetMap} <a href="https://www.mapbox.com/map-feedback/" target="_blank">Improve this map</a>',
            'tileSize' => 512,
            'maxZoom' => 18,
            'zoomOffset' => -1,
        ],
    ];
} );
```

7. Voilá, your Custom Mapbox style:<br><img width="330" alt="grafik" src="https://github.com/user-attachments/assets/ec9e0677-8272-49f6-b08f-bcd663d769fc">
