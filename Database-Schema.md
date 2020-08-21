## `users`

| **column name**  |  **data type** | **details** |
|--- |---|---|
| `id`  | integer  |  not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
|  `email` | string  |  not null, indexed, unique |
|  `password_digest` |  string |  not null |
| `session_token`  |  string | not null, indexed, unique  |
|  `created_at` | datetime  |  not null |
| `updated_at` | datetime | not null |

* index on `[:email, :session_token], unique: true`



## `products`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` | integer  | not null, primary key  |
|  `name` |  string | not null, indexed  |
|  `category` |  string | not null, indexed  |
|  `sub_category` |  string | not null, indexed  |
|  `description` |  text | not null  |
| `size` | string | not null |   
| `price` | float | not null |
| `how_to_use` | text | not null |
| `key_ingredients` | text | not null |
| `suited_to` | string |  |
| `skin_feel` | string |  |
| `dosage` | string |  |
| `texture` | string |  |
| `aroma` | string |  |
| `created_at`  | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* index on `name, unique: true`
* index on `[:category, :sub_category]`




## `shopping_carts`
| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` |  integer |  not null, primary key |
|  `user_id` |  integer |  not null, indexed, foreign key |
|  `checked_out` | boolean  | not null  |
| `created_at`  |  datetime |  not null |
| `updated_at`  | datetime  |  not null |

* `user_id` references `users`
* index on `user_id, unique: true`


## `cart_items`
| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` | integer  |  not null, primary key |
|  `cart_id` |  integer | not null, indexed, foreign key  |
|  `product_id` | integer  |  not null, indexed, foreign key |
| `quantity` | integer | not null |
|  `created_at` |  datetime |  not null |
|  `updated_at` | datetime  |  not null |


* `cart_id` references `shopping_carts`
* `product_id` references `products`
* index on `[:user_id, :product_id], unique: true`




## `orders`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `cart_id` | integer | not null, indexed, foreign key
|  `created_at` | datetime  |  not null |
| `updated_at` | datetime | not null |

* `cart_id` references `shopping carts`
* index on `cart_id, unique: true`