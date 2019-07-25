Using hooks (currently available for "catalog" and "design" tabs), add Extension or any link to admin menu dinamically by adding this to your `Extension.php` file:

~~~php
    // this is function, from every Extension, executed for Admin application
    public function initAdmin() {

        $location = 'admin/menu/design';

        $this->registry->get('hook')->setHook($location, [$this, 'addToAdminMenu']);
    }

    public function addToAdminMenu(&$data): void {

        $id = 'elfindermanager';
        $route = 'common/elfinder';
        $link_name = 'Elfinder File Manager';

        if ($this->registry->get('user')->hasPermission('access', $route)) {
            $data[] = [
              'id'       => $id,
              'icon'     => 'fa-tags',
              'name'     => '<span style="color: green;">' . $link_name . '</span>',
              'href'     => $this->registry->get('url')->link($route, 'token=' . $this->registry->get('session')->data('token'), true),
              'denied'   => ($this->registry->get('user')->hasPermission('access', $route) ? false : true), // available in the future. Taken from DEV repo.
              'children' => [],
            ];
        }
    }
~~~