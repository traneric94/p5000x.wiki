### users

- `GET /api/users` - returns user information of selected photo and user search

- `POST /api/users` - sign up

### session

- `POST /api/session` - log in
- `DELETE /api/session` - log out

### photos

- `GET /api/photos` - returns photos filtered by data/

- `GET /api/photos/:id` - returns photo

- `POST /api/photos` - creates photo

- `PATCH /api/photos/:id` - edit photo

- `DELETE /api/chirps/:id` - remove photo

### followers

- `POST /api/photos/:photo_id/follow` - follow photo
- `DELETE /api/photos/:photo_id/follow` - unfollow photo
