- watermark parameter is added for all methods 
  * https://github.com/copona/copona/commit/acafe4d8226eaffe9dd0d05d4ba13ac16614bbf7
  * https://github.com/copona/copona/commit/c5261cbbd76c1f06719c909aa8d67d4eb4af56fa 
- watermark is managed by config variables (set in themes `functions.php` file

```php
  'config_watermark_resize'    => false,
  'config_watermark_propsize'  => false,
  'config_watermark_downsize'  => false,
  'config_watermark_cropsize'  => false,
  'config_watermark_onesize'   => false,
```

- OR, by adding a parameter to resize method, when calling (either - `false` or `true`)

```php
$this->model_tool_image->{$this->config->get('theme_default_extension_module_slideshow_resize')}(
                        $result['image'],
                        $setting['width'],
                        $setting['height'],
                        "",
                        false //watermark
                    ),
```