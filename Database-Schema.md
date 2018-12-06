# Database Schema

*_all currency will be stored in cent value and divided by 100 in the front end to get dollar amount_*

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `location`        | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `products`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null              |
| `sell_by`     | datetime  | not null              |
| `title`       | string    | not null              |
| `location`    | string    | not null
| `description` | text      |                       |
| `buy_it_now`  | integer   |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

_user id column represents the owner of the product_

## `bids`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `product_id` | integer   | not null, indexed     |
| `bid_amt`    | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

_joins table for many to many relationship between user and product and adding bid amount information_

## watches

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `product_id` | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

_joins table for many to many relationship between product and watcher_
_*unique on user_id and product_id*_

## `product_categories`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `product_id`  | integer   | not null, indexed     |
| `category_id` | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

_joins table for many to many relationship between categories and products_

## `categories`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `photos` (to use as placeholder until AWS lesson)

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `product_id` | integer   | indexed               |
| `url`        | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

_product can have many photos_