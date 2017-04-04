We can set some Theme config settings with `<ThemeDir>/functions.php` file.
Thus - without overwriting Copona controller.

If This file exists, then it's loaded right after all `$this->config` values are loaded. So, if we want to override something, we can do it directly in this functions.php file.


At the moment, file is really simple:

~~~php
$my_theme_settings = array(
    'my_config_key'            => 'my_config_value',
    'KEY2'            => ['a', 'x'],
    ...

);

// All values now ar loaded into config:
foreach ($my_theme_settings as $key => $val) {
    $this->config->set($key, $val);
}
~~~

# Used config variables from this file

## Pagination

### Hide Next, Prev links in Pagination.

To hide pagination "next" and "prev" arrows, set these settings to `true`:
~~~
    'theme_default_pagination_next_hide'            => true
    'theme_default_pagination_prev_hide'            => true
~~~
 * Default: `false` Pagination links "next" and "prev" will be generated in Pagination class.
 * Values: `true` - Pagination links "next" and "prev" will not be generated. Only Last, First.

### Image resize methods for products in Category and Opened product (Product info)
~~~
    'theme_default_product_category_list_resize'  => 'cropsize',
    'theme_default_product_info_thumb_resize'     => 'cropsize',
    'theme_default_product_info_image_mid_resize' => 'resize',
~~~

