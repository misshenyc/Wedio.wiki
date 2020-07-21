## Users 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| username |    string   |   not null, indexed, unique |
| email | right-aligned |   not null, indexed, unique |
| password_digest | string | not null|
|session_token | string | not null, indexed, unique|
|created_at| datetime | not null|
|update_at| datetime | not null|

## Videos 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| title |    string   |   not null |
| description | string |   not null|
| video_link | string | not null|
| play_count | integer | not null|
|creator_id| integer| not null, indexed, unique, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|

## Likes 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| if_like |    boolean |   not null |
|liker_id| integer| not null, indexed, unique, foreign key|
|video_id| integer| not null, indexed, unique of liker, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|

## Comments
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| body| string |   not null|
|commenter_id| integer| not null, indexed, unique, foreign key|
|video_id| integer| not null, indexed, unique, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|

## Comment_votes
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| if_upvote |    boolean |   not null |
|commenter_id| integer| not null, indexed, unique, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|

_## Channels_
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
| channel_name |  string |   not null |
|owner_id| integer| not null, indexed, unique, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|

_##Subscriptions_
note: bonus
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| id |  integer | not null, primary key |
|channel_id| integer| not null, indexed, unique, foreign key|
|subscriber_id| integer| not null, indexed, unique, foreign key|
|created_at| datetime | not null|
|update_at| datetime | not null|



