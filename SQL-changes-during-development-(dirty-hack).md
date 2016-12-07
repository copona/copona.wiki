* SQL changes must be added to `install/opencart.sql` and should work for any fresh installation.
* for installed system, during development, it's  easier to use some `upgrade script`.

At this moment, this is done by adding `upgrade` model and method into Admin `hgeader.php` controller.

Just add SQL changes with DB checks into:
`admin/model/catalog/upgrade.php`
