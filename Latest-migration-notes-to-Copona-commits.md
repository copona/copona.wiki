To commit b6a4b6c07594cf37811c7d5b1a423692cb1d9678 and later
- `functions.php` custom Serial fields definition:
  Also in themes, change config array to:

~~~php
'checkout_serial_fields' => [
      ['key' => 'company_name', 'validate' => false],
      ['key' => 'address_1', 'validate' => false],
      ['key' => 'vat_num', 'validate' => false],
      ['key' => 'reg_num', 'validate' => false],
    ],
~~~