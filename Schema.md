## `user`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, indexed, primary key |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, indexed              |
| `session_token`   | string    | not null, indexed, unique      |
| `image_url`       | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* a `user` has many `tracks`
* a `user` has many authored `comments`
* a `user` has many received `comments` through `tracks` (a user can delete any comment created on tracks they uploaded)

***

## `track`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, primary key |
| `title`       | string    | not null, indexed              |
| `image_url`   | string    |                                |
| `genre`       | string    |                                |
| `description` | text      |                                |
| `length`      | integer   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* a `track` belongs to a `user`
* a `track` has many `comments`
* the `length` is the duration of a `track` in seconds

***

## `comment`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `body`       | text      | not null                       |
| `timestamp`  | integer   | not null                       |
| `track_id`   | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* a `comment` belongs to a `track`
* a `comment` belongs to a `user`
* a `user` has many received `comments` through `tracks` (a user can delete any comment created on a track they uploaded)
* the `timestamp` is the _timed location_ of the `comment` within the `track`
