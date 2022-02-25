## Tables

### products
| Field            | Constraints   | Type               | Description                                                                        |
|------------------|---------------|--------------------|------------------------------------------------------------------------------------|
| brand_id         |               | VARCHAR(255)       | UUID of the Brand (refer to brands table).                                         |
| name             | NN            | VARCHAR(12)        |                                                                                    |
| product_code     | NN, U         | VARCHAR(255)       | Product code from manufacturer.                                                    |
| description      |               | VARCHAR(255)       | Description can be html tag or plain text.                                         |
| image            |               | VARCHAR(255)       | Url image for product thumbnail.                                                   |
| shop_location    |               | VARCHAR(255)       |                                                                                    |
| warranty_days    |               | INTEGER            | Warranty for product in day.                                                       |

### product_images
| Field            | Constraints   | Type               | Description                                                                        |
|------------------|---------------|--------------------|------------------------------------------------------------------------------------|
| product_id       |               | VARCHAR(255)       | UUID of the Product (refer to products table).                                     |
| image            | NN            | VARCHAR(255)       | Url Image for product thumbnail.                                                   |

### product_ratings
| Field              | Constraints | Type               | Description                                                                        |
|--------------------|-------------|--------------------|------------------------------------------------------------------------------------|
| product_sku_id     | NN          | VARCHAR(255)       | UUID of the Product sku (refer to product_skus table).                             |
| order_id           | NN          | VARCHAR(255)       | UUID of the Order (refer to order table).                                          |
| ratings            | NN          | INT(5)             | Rating min = 0, max = 5                                                            |

### product_skus
| Field            | Constraints   | Type               | Description                                                                        |
|------------------|---------------|--------------------|------------------------------------------------------------------------------------|
| product_id       |               | VARCHAR(255)       | UUID of the Product (refer to products table).                                     |
| sku              | NN, U         | VARCHAR(255)       | SKU Code use for communicate with supplier.                                        |
| image            |               | VARCHAR(255)       | Url Image for product thumbnail.                                                   |
| regular_price    | NN            | INT(5)             |                                                                                    |
| sale_price       |               | INT(5)             |                                                                                    |
| unit_in_stock    | NN            | INT(5)             | Unit of sku in stock. Default 0                                                    |

### product_sku_discounts
| Field                | Constraints | Type             | Description                                                                        |
|----------------------|-------------|------------------|------------------------------------------------------------------------------------|
| product_sku_id       | NN          | UUID             | UUID of the Product (refer to products table).                                     |
| type                 | NN          | VARCHAR(255)     | UUID of the Product Attribute (refer to product_attributes table).                 |                                                           
| value                | NN          | INTEGER          | UUID of the Product Attribute (refer to product_attributes table).                 |                                                           
| start_date           | NN          | DATETIME         | UUID of the Product Attribute (refer to product_attributes table).                 |                                                           
| end_date             |             | DATETIME         | UUID of the Product Attribute (refer to product_attributes table).                 |                                                           

### product_variants
| Field                | Constraints | Type             | Description                                                                        |
|----------------------|-------------|------------------|------------------------------------------------------------------------------------|
| product_sku_id       |             | VARCHAR(255)     | UUID of the Product (refer to products table).                                     |
| product_attribute_id |             | VARCHAR(255)     | UUID of the Product Attribute (refer to product_attributes table).                 |                                                           

### product_attributes
| Field                | Constraints | Type             | Description                                                                        |
|----------------------|-------------|------------------|------------------------------------------------------------------------------------|
| name                 |             | VARCHAR(255)     | Name of attribute Ex. Size, Color Etc.                                             |

### product_attribute_options
| Field                 | Constraints | Type          | Description                                                                          |
|-----------------------|-------------|---------------|--------------------------------------------------------------------------------------|
| product_attributes_id |             | VARCHAR(255)  | UUID of the Product Attribute (refer to product_attributes table).                   |
| name                  |             | VARCHAR(255)  | Name of attributes options Ex. XXL, XL, MD, SM and XS                                | 





***


## Commands

### Login
`POST /product/search?keyword={keyword}`
- ใช้สำหรับให้ค้นหาสินค้า

**Request param**
Name     | Type   | Required  | Value         |	 Rule                                  | Description                                         |
---------|--------|-----------|---------------|----------------------------------------|-----------------------------------------------------|
keyword  | String |	Y     | NMD           |	                                       |                                                     |

**Response Example**
```json
{
  "success": true,
  "data": {
    "products": [
      "id": "06b48a3d-0a2d-4c25-8ce5-ae6aa3426d73",
      "name": "รองเท้า NMD",
      "image": "https://cdn.foodddthailand.com/vender/Deli-veggies/products/xmKk71WGULRiP1zEb8FuUsaYMozijcRrRNs3.png",
      "price": 999,
      "price_min": 1000,
      "price_max": 1000,
      "percent_discount": 10,
      "sale_price": 900,
      "sale_price_min": 1000,
      "sale_price_max": 1000,
      "shop_location": "กรุงเทพ",
      "rating": {
         "rating_count": [700, 300, 20, 10, 1],
         "rating_star": 4.8
       }
    ],
  }
}
```


