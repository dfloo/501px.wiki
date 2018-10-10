## `users`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* index on `username, unique: true`
* index on `session_token, unique: true`

## `photos`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`user_id` | string | not null, indexed
`title` | string | not null
`photo_url` | string | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* `user_id` references `users`
* index on `user_id`

## `follows`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`follower_id` | integer | not null, indexed, foreign key
`followee_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `follower_id` and `followee_id` reference `users`

## `likes`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`photo_id` | integer | not null, indexed, foreign key
`user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `user_id` references `users`
* `photo_id` references `photos`

## `comments`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`body` | text | not null
`reply_id` | integer | indexed, foreign key
`photo_id` | integer | not null, indexed foreign key
`user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* `user_id` references `users`
* `photo_id` references `photos`
* `reply_id` references `comments`


