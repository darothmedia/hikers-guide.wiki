# HikersGuide Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  | 
| `last_name`       | string    | not null                  |          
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
| `overview`        | text      | not null                      |
| `description`     | text      |                               |
| `difficulty`      | string    | not null                      |
| `length`          | float     | not null                      |
| `elevation`       | integer   | not null                      |
| `route_type`      | string    | not null                      |
| `latitude`        | float     |                               |
| `longitude`       | float     |                               |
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
| `acreage`         | integer   | not null                      |
| `hours`           | text      |                               |
| `description`     | text      |                               |
| `contact`         | integer   |                               |
| `fb_link`         | string    |                               |
| `twitter_link`    | string    |                               |
| `web_link`        | string    |                               |
| `latitude`        | float     |                               |
| `longitude`            | float     |                               |
| `state`           | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `rating`             | integer   | not null                       |
| `activity_date`      | date      | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `trail_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `author_id`
+ index on `trail_id`
+ `author_id` references `users`
+ `trail_id` references `trails`

## `tags`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `body`            | string    | not null, indexed, unique     |
| `type`            | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `body, unique: true`

## `trail_tags`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `tag_id`          | integer   | not null, indexed, foreign key|
| `trail_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ joins table for `trails`, `tags`
+ `trail_id` references `trails`
+ `tag_id` references `tags`

## `park_tags`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `tag_id`          | integer   | not null, indexed, foreign key|
| `park_id`         | integer   | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ joins table for `parks`, `tags`
+ `park_id` references `parks`
+ `tag_id` references `tags`