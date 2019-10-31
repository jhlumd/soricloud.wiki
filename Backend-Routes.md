## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the public profile of a user
* `POST /api/users` - sign up a new user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks` - returns all tracks
* `GET /api/tracks/:id` - returns a single track
* `DELETE /api/tracks/:id` - delete a track (owner of track)

### `comments`
* `GET /api/tracks/:track_id/comments` - returns all comments on a track
* `POST /api/tracks/:track_id/comments` - post a comment on a track
* `PATCH /api/tracks/:track_id/comments/:id` - edit a comment (author of comment)
* `DELETE /api/tracks/:track_id/comments/:id` - remove a comment (author of comment AND owner of track)
