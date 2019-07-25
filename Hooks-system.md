Available hooks

## Catalog
* `catalog/controller/product/search.php`
  - `$this->hook->getHook('controller/search/product', $data);`
* `catalog/controller/checkout/checkout.php`
  - `$this->hook->getHook('checkout/checkout/index/before');`
  - `$this->hook->getHook('checkout/checkout/guest/before');`
  - `$this->hook->getHook('checkout/guest/after', $data);`
* `catalog/controller/checkout/confirm.php`
  - `$this->hook->getHook('checkout/confirm/index/after', $data);`
*  `catalog/controller/checkout/cart.php`
    - `$this->hook->getHook('checkout/cart/add/beforeadd', $hook_data);`
    - `$this->hook->getHook('checkout/cart/index/afterProducts', $data['products']);`
    - `$this->hook->getHook('checkout/cart/index/afteradd', $data);`
* `catalog/controller/common/home.php`
  - `$this->hook->getHook('controller/home/after', $data);`
* `catalog/controller/product/product.php`
  - `$this->hook->getHook('product/index/after', $data);`
* `catalog/controller/api/ajax.php`
  - `$this->hook->getHook('api/ajax/product', $data);`
* `admin/controller/catalog/product.php`
  - `$this->hook->getHook('product/getCustomFields/after', $data);`
* `system/library/cart/cart.php`
  - `$this->hook->getHook('system/library/cart/cart/getProducts/beforeafter', $product_data);`
* `catalog/controller/common/footer.php` (dev branch)
  - `$this->hook->getHook('footer/index/after', $data);`
* `catalog/controller/product/category.php`
  - `$this->hook->getHook('category/index/after', $data);`
  - `$this->hook->getHook('pagination', $pagination);`
* `catalog/controller/product/search.php`
  - `$this->hook->getHook('pagination', $pagination);`
* `catalog/controller/common/header.php`
  - `$this->hook->getHook('header/index/after', $data);`

## Admin
* `admin/controller/common/column_left.php`
  - `$this->hook->getHook('admin/menu/catalog', $catalog);`
  - `$this->hook->getHook('admin/menu/design', $design);`
  - `$this->hook->getHook('admin/common/column_left/index/menu_catalog/after', $custom_tab);`

## System

* `cystem/library/cart/customer.php`
  - `$this->hook->getHook('system/library/cart/customer/login/success/after');`