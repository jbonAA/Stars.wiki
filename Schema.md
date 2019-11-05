## `Users`

| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first`           | string    | not null                  |
| `last`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `zip`             | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | string    | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `Restaurants`

| Column Name   | Data Type | Details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed         |
| `description` | string    | not null                  |
| `website`     | string    |                           |
| `city`        | string    | not null                  |
| `state`       | string    | not null                  |
| `zip`         | string    | not null                  |
| `address`     | string    | not null                  |
| `stars`       | integer   |                           |
| `delivery`    | boolean   |                           |
| `takeout`     | boolean   |                           |
| `price`       | string    | not null                  |
| `established` | string    | not null                  |
| `phone`       | string    | not null, unique          |
| `hours`       | string    | not null                  |

* index on `name`
* index on `phone, unique: true`

## `Reviews`

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `title`         | string    | not null              |
| `description`   | string    | not null              |
| `restaurant_id` | integer   | not null, foreign_key |
| `user_id`       | integer   | not null, foreign_key |
| `created_at`    | datetime  | not null              |
