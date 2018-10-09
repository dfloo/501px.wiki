## `users`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`follows_id` | integer | indexed foreign key
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* index on `username`, unique: true`
* index on `session_token, unique: true`
* `follows_id` references `users`

## `photos`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`user_id` | string | not null, indexed
`photo_url` | string | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* `user_id` references `users`
* index on `user_id`

## `likes`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`photo_id` | integer | not null, indexed, foreign key
`user_id_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* `user_id` references `users`
* `photo_id` references `photos`

## `comments`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`body` | text | not null
`reply_id` | integer | not null, indexed, foreign key
`photo_id` | integer | not null, indexed foreign key
`user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not  null
`updated_at` | datetime | not null
* `user_id` references `users`
* `photo_id` references `photos`
* `reply_id` references `comments`


