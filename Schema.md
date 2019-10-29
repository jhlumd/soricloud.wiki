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
* a `user` has many people they follow (`follows`)
* a `user` has many followers (`follows`)
* a `user` has many `playlist`s
* a `user` has many liked `track`s (through `like`s)
* a `user` has many `comments`
## `track`