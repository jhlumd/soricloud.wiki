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
* a `user` has many `user`s they follow (through `follows`)
* a `user` has many followers (`user`s through `follows`)
* a `user` has many `playlist`s
* a `user` has many liked `track`s (through `likes`)
* a `user` has many `comment`s
## `track`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `title`      | string    | not null, indexed              |
| `length`     | string    | not null                       |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `album_id`   | integer   | indexed, foreign key           |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* test test test
* test test test
## `album`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test
## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `track_id`   | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* test test test
* test test test
## `follows`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test
## `comment`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test
## `playlist`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test
## `playlist_mapping`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test
## `comment`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, indexed, primary key |
* test test test
* test test test