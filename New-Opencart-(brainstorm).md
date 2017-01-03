Always wanted to organize the structure of opencart, I think very bad, especially this business of catalog and admin, there is little reuse of code mainly in models and configs. I want to leave the Copona in a new organization, I know it's a bit radical, but if you really want to start a new platform totally uncoupled to opencart, this is going to be one of the big differences (:

Come on!

First my idea is to separate the core of Copona into a repository and treat it as a composer package.

Then separate `install/` into a repository and this `install` will be a new one, doing communication with Github and remotely downloading all the source of the project and installing, but that is subject for another issue.

The `system/storage/` folder is just for storing files, like a CDN, so let's keep it in the root, inside it put the folder `image/`

Would be like this:

```
storage/
    |-- cache/
    |-- image/
    |-- logs/
    |-- modification/
    |-- upload/
```

------------------------------------------------


Already the future extensions would be in own folder uses, thus:

```
extensions/
    |-- Copona/
            |-- NewSliderShow/
            |-- AdvencedFilters
            |-- Paypal/
                   |-- catalog/
                   |-- theme/
                   |-- assets/
                   |-- config/
                   |-- route.php
                   |-- Extension.php
                   |-- ...
```

------------------------------------------------


Settings would be by 3 ways:
1) By standard files inside the `config/` folder right in the root;

2) For an `.env` file defining environment variables, there is a library that makes this kind of configuration very legal https://github.com/vlucas/phpdotenv;

3) In `.env` you will have a for example `ENV=production` which besides setting the project environment it will define a folder inside `config/` with that name, for example:

```
config/
    |-- database.php
    |-- testing/
    |-- production/
            |-- database.php
    |-- develop/
```

This is to configure settings for multiple environments at the same time.

------------------------------------------------


The theme will be totally separate in a folder in the root called `themes/` there will be placed all the files belonging to the theme, including the `language/` may end up disagreeing but I think this belongs more to the theme than any other place, And also a class called `Theme.php` which can have theme definitions and make it even more modular in the future.

```
themes/
    |-- Copona/
             |-- assets/
             |-- language/
             |-- template/
             |-- Theme.php
```

------------------------------------------------


And last but not least, the `modules/` folder where the main opencart folders that are `admin/`, `catalog/` and `system/` will be. This folder `core/` will be manipulated only by the composer, being only reading folders for the developer, and can not be edited. The composer will control its versions and update the platform. So when you have some bugfix or minor improvements just give a `composer update copona/core` (:

```
modules/
    |-- catalog/
    |-- admin/
    |-- system/
    |-- migrations/
    |-- tests/
    |-- ...
```

Note The admin route will be configurable and no longer fixed by accessing a folder through the url. So if the developer wants to access by `panel/` or `backend/` he can easily configure this.

------------------------------------------------


In short:

```
config/
core/
extensions/
themes/
storage/
.env
index.pgp
```

I know this is a drastic modification and @arnisjuraga will be scared of it. But I've done a lot of this in my projects and I know it's possible, just want to let me help. Let's build a new ecommerce platform, let Opencart and Arastta outdated against our platform. And make tutorials to further facilitate the migration of extensions and themes. So, shall we go?

@prhost

https://github.com/hassankhan/config

https://github.com/nikic/FastRoute

https://github.com/Respect/Validation
