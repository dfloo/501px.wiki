## `users`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`follows_id` | integer | not null, indexed foreign key
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not  null
`updated_at` | datetime | not null

## `photos`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`user_id` | string | not null, indexed
`gallery_id` | string | not null, indexed
`photo_url` | string | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null

## `likes`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`photo_id` | integer | not null, indexed, foreign key
`user_id_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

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

## `galleries`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`photo_id` | integer | not null, indexed, foreign key
`user_id_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

