# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
session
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
*`GET /api/comments/:id` - returns a comment
*`POST /api/comments` - creates a new comment
*`PATCH /api/comments/:id` - edit a comment
*`DELETE /api/comments/:id` - remove a comment 

### `galleries`
*`GET /api/galleries/:id` - returns a gallery
*`POST /api/galleries` - creates a new gallery
*`PATCH /api/galleries/:id` - edit a gallery
*`DELETE /api/galleries/:id` - remove a gallery 