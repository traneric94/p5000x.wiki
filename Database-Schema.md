#### `users`

| Name              | Data Type  | Details                   |
|:-----------------:|:----------:|:-------------------------:|
| `id`              | integer    | not null, primary key     | 
| `username`        | string     | not null, indexed, unique |
| `email`           | string     | not null, unique          |
| `profile_pic_url` | string     |                           |
| `password_digest` | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`

#### `photos`

| Name            | Data Type   | Details                        |
|:---------------:|:-----------:|:------------------------------:|
| `id`              | integer     | not null, primary key          |
| `title`           | string      |                                |
| `author_id`       | integer     | not null, indexed, foreign key |
| `description`     | text        |                                |
| `image_url`       | string      | not null                       |
| `created_at`      | datetime    | not null                       |
| `updated_at`      | datetime    | not null                       |

+ `author_id` references `users`
+ index on `author_id`

#### `likes`

| Name           | Data Type  | Details                  |
|:--------------:|:------------:|:----------------------:|
| `id`             | integer     | not null, primary key   |
| `user_id`        | integer     | not null, indexed       |
| `photo_id`       | integer     | not null, indexed       |
| `created_at`     | datetime    | not null                |
| `updated_at`     | datetime    | not null                |

+ `user_id` references `users`
+ `photo_id` references `photos`
+ index on `[:photo_id, user_id], unique: true`
+ index on `:user_id, unique true`