* in `functions.php`

~~~php
$this->hook->setHook('api/ajax/product', 'get_featured_products');

function get_featured_products(&$data,&$registry){

    
        $db = $registry->get('db');
        $registry->get('load')->model('catalog/product');
        $registry->get('load')->model('tool/image');
    
        $limit = 2;
        $featured_products = [50,51,52]; // hardcoded Products ID, but you can use eny method to get ID's
        $data['products'] = [];
        
        if($registry->request->get['page']){
            $page = $registry->request->get['page'];
        }
  
        $products = array_slice($featured_products,  ($page-1)*(int)$limit, (int)$limit );
 
        foreach($products as $product_id){
            $product_info = $registry->model_catalog_product->getProduct($product_id);
            // Product data. Bulk PHP from product controller, could be converted to some model method.
             if ($product_info) {
                if ($product_info['image']) {
                    $image = $registry->model_tool_image->{$registry->config->get('theme_default_extension_module_featured')}($product_info['image'], 210, 160);
                } else {
                    $image = $registry->model_tool_image->{$registry->config->get('theme_default_extension_module_featured')}('placeholder.png', 210, 160);
                }

                if ($registry->customer->isLogged() || !$registry->config->get('config_customer_price')) {
                    $price = $registry->currency->format($registry->tax->calculate($product_info['price'], $product_info['tax_class_id'], $registry->config->get('config_tax')), $registry->session->data['currency']);
                } else {
                    $price = false;
                }

                if ((float)$product_info['special']) {
                    $special = $registry->currency->format($registry->tax->calculate($product_info['special'], $product_info['tax_class_id'], $registry->config->get('config_tax')), $registry->session->data['currency']);
                } else {
                    $special = false;
                }

                if ($registry->config->get('config_tax')) {
                    $tax = $registry->currency->format((float)$product_info['special'] ? $product_info['special'] : $product_info['price'], $registry->session->data['currency']);
                } else {
                    $tax = false;
                }

                if ($registry->config->get('config_review_status')) {
                    $rating = $product_info['rating'];
                } else {
                    $rating = false;
                }

                $data['products'][] = array(
                    'product_id'  => $product_info['product_id'],
                    'thumb'       => $image,
                    'name'        => $product_info['name'],
                    'description' => utf8_substr(strip_tags(html_entity_decode($product_info['description'], ENT_QUOTES, 'UTF-8')), 0, $registry->config->get($registry->config->get('config_theme') . '_product_description_length')) . '..',
                    'price'       => $price,
                    'special'     => $special,
                    'tax'         => $tax,
                    'rating'      => $rating,
                    'href'        => $registry->url->link('product/product', 'product_id=' . $product_info['product_id'])
                );
            }
            
        }
        
        $data['template'] = 'ajax/product/moreproducts';
         
        
}
