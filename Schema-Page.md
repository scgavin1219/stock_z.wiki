## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

+ index on `username`
+ `project_id` references `projects`
+ `belongs_to project`

## `favorites`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ `user_id` references `users`
+ `product_id references `product`
+ index on `[:product_id, :user_id], unique: true`
+ `belongs_to product`
+ `belongs_to user`


