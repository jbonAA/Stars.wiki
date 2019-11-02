## Users

|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|       name      |   string  | not null, indexed, unique |
|      email      |   string  | not null, indexed, unique |
|     location    |   string  |          not null         |
| password_digest |   string  |          not null         |
|  session_token  |   string  | not null, indexed, unique |
|    created_at   |  datetime |          not null         |
|    updated_at   |  datetime |                           |

## Restaurants

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| description | string    | not null                  |
| website     | string    |                           |
| city        | string    | not null                  |
| state       | string    | not null                  |
| zip         | string    | not null                  |
| address     | string    | not null                  |
| stars       | integer   |                           |
| delivery    | boolean   |                           |
| takeout     | boolean   |                           |
| price       | string    | not null                  |
| established | string    | not null                  |
| phone       | string    | not null, unique          |
| claimed     | boolean   | not null                  |
| hours       | string    | not null                  |
| open        | boolean   | not null                  |

## Reviews

| Column Name  | Data Type |  Details |
|:------------:|:---------:|:--------:|
|    title     |   string  | not null |
| description  |   string  | not null |
|restaurant_id |  integer  | not null |
|   user_id    |  integer  | not null |
|    stars     |  integer  | not null |
|  created_at  |  datetime | not null |
