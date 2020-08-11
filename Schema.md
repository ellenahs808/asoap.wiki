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
| created_at  | datetime  |  not null |
| updated_at  |  datetime |  not null |

* index on id, unique: true
* index on name

## Cart
|  column name | data type  | details  |
|---|---|---|
|  id | integer  |  not null |
|  user_id |  integer | not null, indexed, foreign key  |
|  item_id | integer  |  not null, indexed, foreign key |
|  created_at |  datetime |  not null |
|  updated_at | datetime  |  not null |