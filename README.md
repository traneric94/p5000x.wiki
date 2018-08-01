#### USERS

| Name           | Data Type  | Details|
|:--------------:|:----------:|:-----------------------:|
|id              | integer    |primary key              |
|username        | string     |not null, indexed, unique|
|profile_pic_url | string     |                         |
|password_digest | string     |not null                 |
|session_token   | string     |not null, indexed, unique|

#### PHOTOS

| Name           | Data Type  | Details|
|:--------------:|:----------:|:-----------------------:|
|id              |integer     |primary key              |
|author_id       |integer     |not null                 |
|description     |text        |                         |
|image_url       |string      |not null                 |

#### FOLLOWERS

| Name           | Data Type  | Details|
|:--------------:|:----------:|:-----------------------:|
|user_id         |integer     | not null, indexed       |
|follower_id     |integer     | not null, indexed       |

***

***
