# H1

* `GET /` `StaticPagesController#root`

# API Endpoints

### `users`
* `GET` `/api/users` - returns user information from User Search
* `POST` `/api/users` - sign up

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `tracks`

* `GET` `/api/tracks` - returns index of relevant tracks (filtered by data/params)
* `GET` `/api/tracks/:id` - shows track
* `GET` `/api/tracks/new` - allows user to upload a track
* `POST` `/api/tracks` - creates track
* `DELETE` `/api/tracks/:id` - deletes track

### `comments`
* `POST` `/api/tracks/:id/comments` - creates comment
* `DELETE` `/api/tracks/:id/comments/:id` - deletes comment