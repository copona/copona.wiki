# Migration Phinx #

Phinx migration allows developers to alter and manipulate databases in a clear and concise way. It avoids the use of writing SQL by hand and instead offers a powerful API for creating migrations using PHP code. Developers can then version these migrations using their preferred SCM system. This makes Phinx migrations portable between different database systems. Phinx keeps track of which migrations have been run so you can worry less about the state of your database and instead focus on building better software.

To use migration you need to run it by command line.

### Create a new migration file run the command below: ###

```
php vendor/bin/phinx create MyNewMigration
```
On Windows: 
```
vendor\bin\phinx.bat create MyNewMigration
```

All migration files are created within the `/migrations` folder

### Example to create a new table: ###

```php
<?php

use Phinx\Migration\AbstractMigration;

class MyNewMigration extends AbstractMigration
{
    /**
     * Migrate Up.
     */
    public function change()
    {
        $users = $this->table('users');
        $users->addColumn('username', 'string', array('limit' => 20))
              ->addColumn('password', 'string', array('limit' => 40))
              ->addColumn('password_salt', 'string', array('limit' => 40))
              ->addColumn('email', 'string', array('limit' => 100))
              ->addColumn('first_name', 'string', array('limit' => 30))
              ->addColumn('last_name', 'string', array('limit' => 30))
              ->addColumn('created', 'datetime')
              ->addColumn('updated', 'datetime', array('null' => true))
              ->addIndex(array('username', 'email'), array('unique' => true))
              ->save();
    }
}
```

### The Migrate command runs all of the available migrations ###

```
php vendor/bin/phinx migrate
```

on Windows:

```
vendor\bin\phinx.bat migrate
```

Example result:

~~~bash
[copona]$ env PATH="/usr/local/php569/bin:$PATH" php vendor/bin/phinx migrate
Phinx by Rob Morgan - https://phinx.org. 0.6.6

using config file ./phinx.php
using config parser php
using migration path /public_html/migrations
warning no environment specified, defaulting to: default
using adapter mysql
using database copona_db
using table prefix oc_

 == 20170201230314 AddTopToInformationTable: migrating
 == 20170201230314 AddTopToInformationTable: migrated 0.0340s

 == 20170201231023 CreateTableImagesForInformationPages: migrating
 == 20170201231023 CreateTableImagesForInformationPages: migrated 0.0126s

 == 20170201231928 AddColumnImageInInformation: migrating
 == 20170201231928 AddColumnImageInInformation: migrated 0.0169s

All Done. Took 0.1623s
~~~

> P.S. `env PATH="/usr/local/php569/bin:$PATH" php`
it's just for a special servers, when you have e.g. multiple php versions.
Anyone else should use just `php vendor/bin/phinx migrate`

**You can learn more from the official Phinx documentation on the link http://docs.phinx.org/en/latest/**