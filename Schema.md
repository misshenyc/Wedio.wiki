## `users` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `first_name` |    string   |   not null, indexed, unique |
| `last_name` |    string   |   not null, indexed, unique |
| `email` | string |   not null, indexed, unique |
| `password_digest` | string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `videos` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `title` |    string   |   not null |
| `description` | string |   not null|
| `play_count` | integer | not null|
|`creator_id`| integer| not null, indexed, unique, foreign key(refer to users table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `likes` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `if_like` |    boolean |   not null |
|`liker_id`| integer| not null, indexed, unique, foreign key|
|`video_id`| integer| not null, indexed, unique of liker, foreign key(refers to the videos table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `comments`
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `body`| string |   not null|
|`commenter_id`| integer| not null, indexed, unique, foreign key(refers to the users table)|
|`video_id`| integer| not null, indexed, unique, foreign key(refers to the videos table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `comment_votes`
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `if_upvote` |    boolean |   not null |
|`commenter_id`| integer| not null, indexed, unique, foreign key(refers to the users table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `channels`
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `channel_name` |  string |   not null |
|`owner_id`| integer| not null, indexed, unique, foreign key(refers to the users table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

## `subscriptions`
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
|`channel_id`| integer| not null, indexed, unique, foreign key(refers to the channels table)|
|`subscriber_id`| integer| not null, indexed, unique, foreign key(refers to the users table)|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|



