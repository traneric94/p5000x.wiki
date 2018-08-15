#### `users`

| Name              | Data Type  | Details                   |
|:-----------------:|:----------:|:-------------------------:|
| `id`              | integer    | not null, primary key     | 
| `username`        | string     | not null, indexed, unique |
| `email`           | string     | unique                    |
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
| `title`           | string      | not null                       |
| `author_id`       | integer     | not null, indexed, foreign key |
| `description`     | text        |                                |
| `image_url`       | string      | not null                       |
| `created_at`      | datetime    | not null                       |
| `updated_at`      | datetime    | not null                       |

+ `author_id` references `users`
+ index on `author_id`

#### `follows`

| Name           | Data Type  | Details                  |
|:--------------:|:------------:|:----------------------:|
| `id`             | integer     | not null, primary key |
| `follower_id`    | integer     | not null, indexed     |
| `followee_id`    | integer     | not null, indexed     |
| `created_at`     | datetime    | not null              |
| `updated_at`     | datetime    | not null              |

+ `follower_id` references `users`
+ `followee_id` references `users`
+ index on `[:follower_id, :followee_id], unique: true`
+ index on `:followee_id, unique true`