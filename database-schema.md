## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `username_id`     | integer   | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `avatar`          | string    | not null, default         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |