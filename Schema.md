# Database Schema

## `users`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `first_name`      |  string   | not null                  |
| `last_name`       |  string   | not null                  |
| `age`             |  integer  | not null                  |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- has_many `photos`
- has_many `comments`
- has many `likes`

## `photos`
| column name        | data type | details                        |
| :-----------       | :-------: | :----------------------------- |
| `id`               |  integer  | not null, primary key          |
| `photographer_id`  |  integer  | not null, indexed, foreign key |
| `caption`          |  text     |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

- `photographer_id` references `users`
- index on `photographer_id`
- belongs_to `user`


## `comments`
| column name        | data type | details                        |
| :-----------       | :-------: | :----------------------------- |
| `id`               |  integer  | not null, primary key          |
| `photo_id`         |  integer  | not null, indexed, foreign key |
| `commentor_id`     |  integer  | not null, indexed, foreign key |
| `body`             |  text     |                                |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

- `commentor_id` references `users`
- index on `commentor_id`
- belongs_to `user`

- `photo_id` references `photos`
- index on `photo_id`
- belongs_to `photo`


## `likes/favorites`
| column name        | data type | details                        |
| :-----------       | :-------: | :----------------------------- |
| `id`               |  integer  | not null, primary key          |
| `liker_id`         |  integer  | not null, indexed, foreign key |
| `photo_id`         |  integer  | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

- `liker_id` references `users`
- index on `liker_id`
- belongs_to `liker`

- `photo_id` references `photos`
- index on `photo_id`
- belongs_to `photo`


