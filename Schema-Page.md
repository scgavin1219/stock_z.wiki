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

##`categories`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| category        | string    | not null, unique          |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |



## `listings`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| price       | float     | not null                       |
| description | text      | not null                       |
| brand       | string    | not null                       |
| image       | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
+ `belongs_to user`
+ `user_id` references `users`
+ `product_id references `product`

## `reviews`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | bigint    | not null, primary key          |
| product_id     | integer   | not null, indexed, foreign key |
| user_id        | integer   | not null, indexed, foreign key |
| rating         | integer   | not null                       |
| written_rating | text      |                                |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |
+ `belongs_to user`
+ `user_id` references `users`
+ `product_id references `product`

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

## `cart`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| product_id  | bigint    | not null, indexed, foreign key |
| cost        | float     | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on `user_id`
+ `belongs_to user`
+ `has_many cart_items`

## `cart_items`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null, primary key          |
| product_id  | bigint    | not null, indexed, foreign key |
| cart_id     | bigint    | not null, foreign_key          |
| cost        | float     | not null                       |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on `product_id`
+ `belongs_to cart`
+ `belongs_to product`
+ `has_many cart_items`
+ `product_id references products`
+ `cart_id references cart`

