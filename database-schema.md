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

## `servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `image`       | string    | not null, default              |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `text channels`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| server_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `memberships`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `server_id`   | integer   | not null, indexed, foreign key |
| `custom_name` | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `conversations`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user1_id    | integer   | not null, indexed, foreign key |
| user2_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |