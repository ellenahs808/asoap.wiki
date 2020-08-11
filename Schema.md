## Users

| column name  |  data type |  details |
|---|---|---|
| id  | integer  |  not null, primary key |
|  email | string  |  not null, indexed, unique |
|  password_digest |  string |  not null |
| session_token  |  string | not null, indexed, unique  |
|  created_at | datetime  |  not null |
| updated_at | datetime | not null |

* index on email, unique: true
* index on session_token, unique: true



## Items

|  column name | data type  |  details |
|---|---|---|
|  id | integer  | not null, indexed, unique  |
|  name |  string | not null, indexed  |
|  description |  text | not null  |
| buyer_id | integer | not null, indexed, foreign key |      _do I need this?_
| created_at  | datetime  |  not null |
| updated_at  |  datetime |  not null |

* index on id, unique: true
* index on name
* buyer_id references users



## BuyersItems

| column name  |  data type | details  |
|---|---|---|
|  buyer_id | integer  | not null, indexed, foreign key  |
|  item_id |  integer | not null, indexed, foreign key  |
| created_at  |  datetime |  not null |
| updated_at  | datetime  |  not null |

* buyer_id references users
* item_id references items
* index on [:buyer_id, :item_id], unique: true


## Cart
|  column name | data type  | details  |
|---|---|---|
|  id | integer  |  not null |
|  user_id |  integer | not null, indexed, foreign key  |
|  item_id | integer  |  not null, indexed, foreign key |
|  created_at |  datetime |  not null |
|  updated_at | datetime  |  not null |

* user_id references users
* item_id references items
* index on [:user_id, :item_id], unique: true