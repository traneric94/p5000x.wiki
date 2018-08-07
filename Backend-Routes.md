# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information of photos, and user search
+ `POST /api/users` - sign up

### `session`
+ ` POST /api/session` - log in
+ ` DELETE /api/session` - log out

### `photos`
+ `GET /api/photos` - returns relevant photos (filtered via `data`/`params`)
+ `GET /api/photos/:id` - returns a photo
+ `POST /api/photos` - posts a photo
+ `PATCH /api/photos:id` - edit a photo
+ `DELETE /api/photos/:id` - remove a photo

### `likes`
+ `POST /api/photos/:photo_id/likes` - like a photo
+ `DELETE /api/photos/:photo_id/likes` - unlike a photo

