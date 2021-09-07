* Requirements, support
 * PHP version: targeting 5.6 until December 31, 2018 (http://php.net/supported-versions.php)
* Get current `catalog` language:
 * `$this->session->data['language']` - returns catalog language code ("en", "fr")

## Custom dynamic CSS from extensions or controllers

This is not implemented, but You can use some Config variable to set custom css anywhere on site. 
Then implement output of this setting value into header or anywhere on in template:

```
    $custom_css = " /* extensions/cartBonusProduct */ ";
    $this->config->set('custom_css', $this->config->get('custom_css') . $custom_css);
```
## $this->config->get( _string_ $var  )

* `theme_name` -> `default` | `current theme folder name`
 * simplica
 * default
* `theme_uri` -> `DIR_TEMPLATE . $this->config->get('theme_name')`
 * /home/www/public_html/catalog/view/theme/default
 * /home/www/public_html/catalog/view/theme/fortuna

## $this->document->addScriptVersioned()
## $this->document->addStyleVersioned()

here: https://github.com/copona/copona/commit/2781e15b7f5446bfa1e7a3add4047db81eab1cbe from https://github.com/opencart/opencart/pull/5455

