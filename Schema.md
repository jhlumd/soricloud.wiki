## `user`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, indexed, primary key |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, indexed              |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* a `user` has many `tracks`s
* a `user` has many `comment`s

***

## `track`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `title`      | string    | not null, indexed              |
| `length`     | string    | not null                       |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* test test test
* test test test

***

## `comment`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `track_id`   | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* test test test
* test test test
