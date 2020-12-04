# user
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# product
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `type_id`    | integer   | not null, indexed     |
| `description`| string    | not null              |
| `price`      | integer   | not null              |
| `created_at` | datetime  | not null, indexed     |
| `updated_at` | datetime  | not null              |
* index on `name`
* index on `price`
* index on `type_id` - this will be used to categorize product by type to render their index page

# type
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `type`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# cart
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `buyer_id`   | integer   | foreign key, indexed  |
| `quantity`   | integer   | not null              |
| `total_cost` | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `buyer_id
* `buyer_id` references `user`
* `buyer_id` can be null for guest to add to cart until checkout

# cart_products
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `cart_id`    | integer   | not null, foreign key, indexed |
| `product_id` | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `cart_id`
* index on `product_id`
* `cart_id` references cart
* `product_id` references product

# review
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `author_id`  | integer   | not null, foreign key, indexed |
| `product_id` | integer   | not null, foreign key, indexed |
| `score`      | integer   | not null                       |
| `comment`    | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `author_id`
* index on `product_id`
* `author_id` references a user
* `product_id` references product