Available hooks

* `catalog/controller/product/search.php`
  - `$this->hook->getHook('controller/search/product', $data);`
* `catalog/controller/checkout/checkout.php`
  - `$this->hook->getHook('checkout/guest/after', $data);`
* `catalog/controller/checkout/confirm.php`
  - `$this->hook->getHook('checkout/confirm/index/after', $data);`
* `catalog/controller/common/home.php`
  - `$this->hook->getHook('controller/home/after', $data);`
