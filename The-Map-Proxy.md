The plugin comes with a proxy mechanism for map tiles. If enabled the Browser will load the tiles from your server rather than directly from the tile provider.

Use the proxy to hide sensitive credentials in the tile URL or for compliance with local privacy regulations like the European GDPR.

To activate the proxy for each Plugin provisder individually go to the plugin settings and check "Enable Proxy".
<img width="1015" alt="grafik" src="https://github.com/user-attachments/assets/da7b2889-c7e6-46df-a3f0-f4c93a224dce" />

**Enable proxy mode globally** by hooking into the filter `acf_osm_force_proxy`.
```php
add_filter( 'acf_osm_force_proxy', '__return_true');
```

The proxy server lives in `wp-content/maps/` and is no more than a `.htaccess`and a small PHP file.
The configuration is saved in `wp-content/uploads/acf-osm-proxy-config.php` and is updated every time the settings are saved.

### WP-CLI Commands
Set up the proxy server in `wp-content/maps/`.
```shell
wp map-proxy install
```

Set up the proxy server in `wp-content/maps/`.
```shell
wp map-proxy install --force
```

Remove proxy server from `wp-content/maps/`.
```shell
wp map-proxy uninstall
```

Save proxy configuration in `wp-content/uploads/`.
```shell
wp map-proxy configure
```


### Multisite
In Multisites the default proxy settings (from the main blog) are saved in `wp-content/maps/acf-osm-proxy-config.php`. Each blog may override the settings individually in its own upload directory. 