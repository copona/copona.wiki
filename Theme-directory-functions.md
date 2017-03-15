We can set some config settings without overwriting Copona controller whith functions.php file, located in theme directory.

```
$my_theme_settings = array(
    'my_config_key'            => 'my_config_value',
);

foreach ($my_theme_settings as $key => $val) {
    $this->config->set($key, $val);
}
```


## pagination
1. We can show or hide paggination "next" and "prev" arrows:

```
    'theme_default_pagination_next'            => true
    'theme_default_pagination_prev'            => true,
```
Default values are `false`