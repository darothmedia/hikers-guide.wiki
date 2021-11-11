# HikersGuide Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first name`      | string    | not null                  | 
| `last name`       | string    | not null                  |          
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `trails`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | string    | not null, indexed, unique     |
| `difficulty`      | string    | not null                      |
| `trail_conditions`| string    | not null                      |
| `activity_type`   | string    | not null                      |
| `park_id`         | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`
+ index on `park_id`
+ `park_id` references `parks`

## `parks`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | string    | not null, indexed, unique     |
| `state`           | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `rating`             | integer    | not null                       |
| `activity_type`      | string    | not null                       |
| `activity_date`      | datetime  | not null                       |
| `trail_conditions`   | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `trail_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `author_id`
+ index on `trail_id`
+ `author_id` references `users`
+ `trail_id` references `trails`