## Store functions
* Product Groups
* PHPMAiler integration
* Language management - languages loaded by code, from Directory name from DB 
* new Password hashing - password_hash functions for passwords
* installation improvements: many fixes in installation steps. Changes in default user, hostname.
* Default Tax Class
* Tax with vat input for products
* Encryption/Security improvements:
 * Remove mcrypt_create_iv from session ID generation https://github.com/copona/copona/commit/2ebb433878dd605d68d81503d47c1597d5cb4a3a 
 * drop in replacement for OC's Encryption class https://github.com/copona/copona/commit/6648d124ea733da4afd0c99edda8398722f7f4b2 
 * update installation (check for OpenSSL rather than Mcrypt https://github.com/copona/copona/commit/dcdf21ecfb30eb7ebb983b06d9345737ba30f1fc
* Openbay removal https://github.com/copona/copona/commit/41de76cdcaa4d5bff5e5826196c00adb09ad24d1 
* Module "Featured Catgories"

## Admin area
* Save and Continue buttons in Admin area
* Admin menu - saved in session, not flickering anymore
* When you "copy" a product, it will add ' (copy)' to the name of new product
* autocomplete now has "keepDropdown" property - if it's set to true - dropdown will not disapear oin choose.
* **Alert message in admin, if form has been changed and not saved.**
* From admin interface, it would be useful to be able to view products that are in a category, as well as products that use a specific option. 
* Category Filtering in admin with autocomplete

## Developer
* Composer support
* Docker support
* Theme specific settings, functions etc by `functions.php` file in theme dir.
* Content Meta Data table

### 2017-Q2
* Developer friendly:
 * Whoops
 * Hooks
 * Theme's `functions.php` for different override
 * `/extensions` folder for Module separation. Feeds and Shipping extensions integrated. Controllers working
 * Title on Slideshow Banners. Multilingual.

### 2017-Q3 (current)
* Docker support (fixed)



# Images
* few new image resize functions:
 * cropsize
 * onesize 
 * downsize
 * propsize
* [[Watermark management]]

