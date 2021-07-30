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

+ index on `[username, username_id]`, `unique: true`
+ has many `conversations`
+ has many `memberships`
+ has many `joined_servers` through `memberships`
+ has many `owned_servers`
+ has many `messages`


## `servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `image`       | string    | not null, default              |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `owner_id` will point to `users` - each `server` will belong to a `user`
+ belongs to an `owner`
+ has many `text_channels`
+ has many `memberships`
+ has many `members` through `memberships`


## `text_channels`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `server_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `[name, server_id]`, `unique: true`
+ `server_id` will point to `servers` - each `text_channel` will belong to a `server`
+ belongs to a `server`
+ has many `messages`


## `messages`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `messageable` | reference | not null, indexed, polymorphic |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `[messageable_id, messageable_type]`, `unique: true`
+ `messageable` can be a text channel or a conversation
+ `messageable_id` will point to either `conversations` or `text_channels` - each `message` will belong to either a `conversation` or a `text_channel`
+ `author_id` will point to `users` - each `message` will belong to a `user`
+ belongs to a `text_channel` or a `conversation`
+ belongs to an `author`


## `memberships`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `server_id`   | integer   | not null, indexed, foreign key |
| `custom_name` | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `[user_id, server_id]`, `unique: true`
+ joins table connecting `users` and `servers`
+ belongs to a `user` and a `server`


## `conversations`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user1_id    | integer   | not null, indexed, foreign key |
| user2_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on `[user1_id, user2_id]`, `unique: true`
+ joins table connecting two `users`
+ belongs to two `users`
+ has many `messages`