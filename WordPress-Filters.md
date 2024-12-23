## `acf_osm_geocoder_options`

Filter init options for leaflet geocoder (JS).
 - [Object Reference](https://www.liedman.net/leaflet-control-geocoder/docs/interfaces/geocodercontroloptions.html)
 - [Filter Doc](https://github.com/mcguffin/acf-openstreetmap-field/blob/4d39230672ae962910fd8b13a162fe192e255280/include/ACFFieldOpenstreetmap/Core/Core.php#L128-L146)

### Example
```php
add_filter('acf_osm_geocoder_options', function( $geocoder_options ) {
    // Maps and borders have a colonial connotation. Using 19th century language seems more than appropriate.
    $geocoder_options['errorMessage'] = __('Sapperlot, es ist entzwei!');
    return $geocoder_options;
});
```

## `acf_osm_nominatim_options`

Filter init options for nominatim geocoder.

 - [Object Reference](https://www.liedman.net/leaflet-control-geocoder/docs/interfaces/nominatimoptions.html)
 - [Filter Doc](https://github.com/mcguffin/acf-openstreetmap-field/blob/4d39230672ae962910fd8b13a162fe192e255280/include/ACFFieldOpenstreetmap/Core/Core.php#L148-L159)

### Example
```php
add_filter('acf_osm_nominatim_options', function( $nominatim_options ) {
    // most people on earth speak chinese
    $nominatim_options['geocoderQueryParams']['accept-language'] = 'zh';
    $nominatim_options['reverseQueryParams']['accept-language'] = 'zh';
    return $nominatim_options;
});
```

## `acf_osm_leaflet_providers`

Filter available map layers. Please refer to the [Leaflet Providers](https://github.com/leaflet-extras/leaflet-providers/blob/54b5b35ca1825c255391f06c727a1d2edd452f3e/leaflet-providers.js#L78) source.

### Examples

#### Just adding a provider
```php
add_filter('acf_osm_leaflet_providers', function( $providers ) {
    $providers[ 'WorldDominationMap' ] = array(
        'url' => 'https://{s}.dr-evil-maps.luna/{x}/{y}/{z}.png',
        'options' => array(
            'attribution' => '&copy; Me and my Mini-Me, 2001',
        ),
    );
    return $providers;
});
```

#### Adding a provider with API-Key

```php
add_filter('acf_osm_leaflet_providers', function( $providers ) {
    $providers[ 'WorldDominationMap' ] = array(
        'url' => 'https://{s}.dr-evil-maps.luna/{x}/{y}/{z}.png?access_token={access_token}',
        'options' => array(
            'attribution' => '&copy; Me and my Mini-Me, 2001',
            'access_token' => 'sdjfw46rxcnw46rw47rxw476n4w7rfn47',
                // replace with your own api key.
        ),
    );
    return $providers;
});
```

#### Adding a provider with configurable API-Key

```php
add_filter('acf_osm_leaflet_providers', function( $providers ) {
    $providers[ 'WorldDominationMap' ] = array(
        'url' => 'https://{s}.dr-evil-maps.luna/{x}/{y}/{z}.png?access_token={access_token}',
        'options' => array(
            'attribution' => '&copy; Me and my Mini-Me, 2001',
            'access_token' => '<Insert Access Token Here>',
        ),
    );
    return $providers;
});
```

## `acf_osm_force_proxy`

Force proxy mode for all tile providers. (@see [Map Proxy](./The-Map-Proxy))

### Example
```php
add_filter( 'acf_osm_force_proxy', '__return_true' );
```

## `acf_osm_marker_classname`

Filters the markers class name.

### Example
```php
add_filter( 'acf_osm_marker_classname', function( $classname ) {
    return classname . ' my-marker-classname';
});
```
## `acf_osm_marker_html`

Override marker HTML.

### Example

#### PHP
```php
add_filter('acf_osm_marker_html', function( $html ){
    return '<div class="my-marker"></div>';
});
```

#### CSS
Draw a small red Circle:
```css
.my-marker {
    display:block;
    width:20px;
    height:20px;
    border-radius:10px;
    border:2px solid #f00;
    margin-top:-4px;
    margin-left:-4px;
}
```
Leaflet marker has a margin top/left of -6px from the map position. We have to subtract another 4px to match the center of the circle with the map position.

## `acf_osm_marker_icon`

### Example
Should return the arguments passed to [`L.icon`](https://leafletjs.com/reference-1.5.0.html#icon).

```php
add_filter('acf_osm_marker_icon', function( $icon ) {
    return array(
        'iconUrl'     => 'http://example.com/img/map-marker.svg',
        'iconSize'    => [ 40, 60 ],
        'iconAnchor'  => [ 20, 50 ],
    );
});
```

Anchor position is relative to the top left corner:

![Icon Geometry](https://user-images.githubusercontent.com/402988/64158715-448c1680-ce39-11e9-9104-d3277089801e.png)


