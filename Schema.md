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

## Businesses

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
| price       | string    | not null                  |
| established | string    | not null                  |
| phone       | string    | not null, unique          |
| claimed     | boolean   | not null                  |
| hours       | string    | not null                  |
| open        | boolean   | not null                  |

## Dishes

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|     name    |   string  |        not null       |
| description |   string  |        not null       |
| business_id |  integer  |        not null       |
|      id     |  integer  | not null, primary key |
|    price    |   string  |        not null       |
|    stars    |  integer  |        not null       |
|  created_at |  datetime |        not null       |

## Reviews

| Column Name | Data Type |  Details |
|:-----------:|:---------:|:--------:|
|    title    |   string  | not null |
| description |   string  | not null |
| business_id |  integer  | not null |
|   user_id   |  integer  | not null |
|    stars    |  integer  | not null |
|  created_at |  datetime | not null |

## Business Reviews

| Column Name | Data Type |          Details          |
|:-----------:|:---------:|:-------------------------:|
|      id     |  integer  |   not null, primary key   |
|  review_id  |  integer  | not null, indexed, unique |
| business_id |  integer  | not null, indexed, unique |

## Business Dishes

| Column Name | Data Type |          Details          |
|:-----------:|:---------:|:-------------------------:|
|      id     |  integer  |   not null, primary key   |
|  dish_id    |  integer  | not null, indexed, unique |
| business_id |  integer  | not null, indexed, unique |

## User Reviews

| Column Name | Data Type |          Details          |
|:-----------:|:---------:|:-------------------------:|
|      id     |  integer  |   not null, primary key   |
|  review_id  |  integer  | not null, indexed, unique |
|   user_id   |  integer  |     not null, indexed     |

## User Bookmarks

| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|   user_id   |  integer  |   not null, indexed   |
| business_id |  integer  |   not null, indexed   |

