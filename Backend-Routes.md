# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints

### `users`
* `GET /api/users` - returns all users information
* `GET /api/users/:id` - returns single user information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photos`
* `GET /api/photos` - returns relevant photos (filtered by data/params)
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - creates a photo
* `PATCH /api/photos/:id` - edit a photo
* `DELETE /api/photos/:id` - remove a photo

### `likes`
* `POST /api/photos/:photo_id/likes` - like a photo
* `DELETE /api/photos/:photo_id/likes` - unlike a photo

### `comments`
* `GET /api/photos/:photo_id/comments` - returns all comments associated with a photo
* `GET /api/photos/:photo_id/comments/:id` - returns a single comment
* `POST /api/photos/:photo_id/comments` - creates a new comment
* `PATCH /api/photos/:photo_id/comments/:id` - edit a comment
* `DELETE /api/photos/:photo_id/comments/:id` - remove a comment 
