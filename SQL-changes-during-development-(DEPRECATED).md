> # Phinx migration must be used for any future upgrades!


### Manual PHP checks for DB changes

* SQL changes must be added to `install/opencart.sql` and should work for any fresh installation.
* for installed system, during development, it's  easier to use some `upgrade script`.

At this moment, this is done by adding `upgrade` model and method into Admin `hgeader.php` controller.

Just add SQL changes with DB checks into:
`admin/model/catalog/upgrade.php`

E.g.:

~~~php
$db_check = $this->db->query("SHOW COLUMNS FROM " . DB_PREFIX . "banner_image LIKE 'sort_order'");
  if (!$db_check->num_rows) {
    $this->db->query("ALTER TABLE `" . DB_PREFIX . "banner_image` ADD  
`sort_order` int(3) NOT NULL DEFAULT '0' AFTER `image`;");
}
~~~
