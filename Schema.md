## users

| column name  |  data type |  details |
|--- |---|---|
| id  | integer  |  not null, primary key |
|  email | string  |  not null, indexed, unique |
|  password_digest |  string |  not null |
| session_token  |  string | not null, indexed, unique  |
|  created_at | datetime  |  not null |
| updated_at | datetime | not null |

* index on email, unique: true
* index on session_token, unique: true



## items

|  column name | data type  |  details |
|---|---|---|
|  id | integer  | not null, primary key  |
| category_id | integer | not null, indexed, unique |
|  name |  string | not null, indexed  |
|  description |  text | not null  |
| price | float | not null |   
| created_at  | datetime  |  not null |
| updated_at  |  datetime |  not null |

* index on category_id, unique: true
* index on name
* buyer_id references users




## shopping_carts
|  column name | data type  | details  |
|---|---|---|
|  id |  integer |  not null, primary key |
|  user_id |  integer |  not null, indexed, foreign key |
| item_id  |  integer |  not null, indexed, foreign key |
|  checked_out | boolean  | not null  |
| created_at  |  datetime |  not null |
| updated_at  | datetime  |  not null |

* user_id references users
* item_id references items
* index on [:user_id, :item_id], unique: true


## cart_items
|  column name | data type  | details  |
|---|---|---|
|  id | integer  |  not null, primary key |
|  cart_id |  integer | not null, indexed, foreign key  |
|  item_id | integer  |  not null, indexed, foreign key |
| quantity | integer | not null |
|  created_at |  datetime |  not null |
|  updated_at | datetime  |  not null |


* cart_id references shopping_carts
* item_id references items
* index on [:user_id, :item_id], unique: true


## categories

|  column name | data type  | details  |
|---|---|---|
|  id |  integer |  not null, primary key |
|  created_at |  datetime |  not null |
|  updated_at | datetime  |  not null |