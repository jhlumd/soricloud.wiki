## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:user_id` - returns user public profile
* `POST /api/users` - sign up a new user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks` - returns all tracks
* `GET /api/tracks/:track_id` - returns a single track

### `comments`
* `GET /api/tracks/:track_id/comments` - returns all comments on a track
* `POST /api/tracks/:track_id/comments` - post a comment on a track
