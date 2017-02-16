* Requirements, support
 * PHP version: targeting 5.6 until December 31, 2018 (http://php.net/supported-versions.php)
* Get current `catalog` language:
 * `$this->session->data['language']` - returns catalog language code ("en", "fr")

## $this->config->get( _string_ $var  )

* `theme_name` -> `default` | `current theme folder name`
 * simplica
 * default
* `theme_uri` -> `DIR_TEMPLATE . $this->config->get('theme_name')`
 * /home/www/public_html/catalog/view/theme/default
 * /home/www/public_html/catalog/view/theme/fortuna

