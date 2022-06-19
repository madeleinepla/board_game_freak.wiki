# Postgres Database Schema
## `users`
|    column name    | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many lists`
* `has_many likes`
* `has_many comments`

## `games`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `tagline`     | text      | not null                       |
| `description` | text      | not null                       |
| `year`        | integer   | not null                       |
| `designer`    | string    | not null                       |
| `artist`      | string    | not null                       |
| `publisher`   | string    | not null                       |
| `min_players` | integer   | not null                       |
| `max_players` | integer   | not null                       |
| `min_playtime`| integer   | not null                       |
| `max_playtime`| integer   | not null                       |
| `age`         | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `has_many list_items`

## `lists`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `author_id` references `users`
* index on `author_id`
* `belongs_to author`

## `list_likes`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `list_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `list_id` references `lists`
* index on `[list_id, :user_id], unique: true`
* `belongs_to list`
* `belongs_to user`

## `list_comments`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `list_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `list_id` references `lists`
* `belongs_to list`
* `belongs_to user`

## `list_items`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `list_id`     | integer   | not null, indexed, foreign key |
| `game_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `list_id` references `lists`
* `game_id` references `games`
* index on `list_id`
* index on `game_id`
* `belongs_to list`
* `belongs_to game`

## `list_item_likes`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `list_item_id`| integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `list_item_id` references `lists_items`
* index on `[list_item_id, :user_id], unique: true`
* `belongs_to list_item`
* `belongs_to user`

## `list_item_comments`
|  column name  | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `list_item_id`| integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `list_item_id` references `list_items`
* `belongs_to list_item`
* `belongs_to user`