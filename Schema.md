# `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `age`             | integer   | not null                  |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |

- index on `email`, unique: true
- index on `name`
- index on `session_token`, unique: true

# `pins`

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `user_id`
- `userId` references `user` 

# `boards`

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| `id`         | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | string    |                                |
| `public`      | boolean   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- Index on `user_id`
- `user_id` references `users`

# `pin_boards` 

| Column Name | Data Type |          Details          |
|:-----------:|:---------:|:-------------------------:|
| `id`          | integer   | not null, primary key     |
| `pin_id`      | integer   | not null, indexed         |
| `board_id`    | integer   | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

This is a joins Table 

- Index on `pin_id`
- Index on [:board_id, :pin_id], unique: true

# `saves` 

| Column Name | Data Type |          Details          |
|:-----------:|:---------:|:-------------------------:|
| `id`          | integer   | not null, primary key     |
| `pin_id`      | integer   | not null, indexed         |
| `user_id`     | integer   | not null, indexed, unique |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
| `created_at`  | datetime  | not null                  |

This is a joins Table 

- Index on `pin_id`
- Index on [:user_id, :pin_id], unique: true

# `follows`

| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followed_id` | integer   | not null, indexed, foreign key |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |

- Index on `follower_id`
- Index on `followed_id`
- `follower_id` references users
- `followed_id` references users

