Filter available map layers. Please refer to the [Leaflet Providers](https://github.com/leaflet-extras/leaflet-providers/blob/54b5b35ca1825c255391f06c727a1d2edd452f3e/leaflet-providers.js#L78) source.

## Examples

### Just adding a provider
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

### Adding a provider with API-Key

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

### Adding a provider with configurable API-Key

```php
add_filter('acf_osm_leaflet_providers', function( $providers ) {
    $providers[ 'WorldDominationMap' ] = array(
        'url' => 'https://{s}.dr-evil-maps.luna/{x}/{y}/{z}.png?access_token={access_token}',
        'options' => array(
            'attribution' => '&copy; Me and my Mini-Me, 2001',
            'access_token' => '<Insert Access Token Key Here>',
        ),
    );
    return $providers;
});
```

