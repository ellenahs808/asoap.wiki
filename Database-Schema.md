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

* index on `[:email, :session_token, :order_history], unique: true`



## `products`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` | integer  | not null, primary key  |
|  `name` |  string | not null, indexed  |
|  `description` |  text | not null  |
| `price` | float | not null |   
| `size` | string | not null |
| `instructions` | text | not null |
| `category_id` | integer | not null, indexed, unique |
| `sub_category_id` | integer | not null, indexed, unique |
| `created_at`  | datetime  |  not null |
| `updated_at`  |  datetime |  not null |

* index on `name`
* index on `[:category_id, :sub_category_id], unique: true`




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


## `categories`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` |  integer |  not null, primary key |
|  `name` |  string |  not null |
|  `created_at` |  datetime |  not null |
|  `updated_at` | datetime  |  not null |

## `sub_categories`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` |  integer |  not null, primary key |
|  `name` |  string |  not null |
|  `created_at` |  datetime |  not null |
|  `updated_at` | datetime  |  not null |


## `orders`

| **column name**  |  **data type** | **details** |
|---|---|---|
|  `id` |  integer |  not null, primary key |
| `cart_id` | integer | not null, indexed, foreign key
|  `created_at` | datetime  |  not null |
| `updated_at` | datetime | not null |

* `cart_id` references `shopping carts`
* index on `cart_id, unique: true`