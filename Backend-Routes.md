## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the public profile of a user/artist
* `POST /api/users` - sign up a new user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks` - returns all tracks
* `POST /api/tracks` - upload a track
* `GET /api/tracks/:id` - returns a track's show page
* `DELETE /api/tracks/:id` - delete a track (owner of track)

### `comments`
* `GET /api/tracks/:track_id/comments` - returns all comments on a track (part of a track's show page)
* `POST /api/comments` - post a comment on a particular track (avoid superfluous _create_ route)
* `PATCH /api/tracks/:track_id/comments/:id` - edit a comment (author of comment)
* `DELETE /api/tracks/:track_id/comments/:id` - remove a comment (author of comment AND owner of track)
