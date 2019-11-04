## Component Hierarchy
* `Root`
  * `App`
    * Top `NavBar`
    * (Main Content Components)
    * Bottom music player `Footer`

## Main Content Components

***

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

***

* `/feed`
  * `TrackIndex`
    * `TrackIndexItem`

***

* `/users/:userId`
  * `UserShow` / `ProfileComponent`
  * `TrackIndex`
    * `TrackIndexItem`

***

* `/tracks/:trackId`
  * `TrackShow`
  * `CommentIndex`
    * `CommentIndexItem`
  * `/tracks/:trackId/comments/new`
    * `CommentForm`
  * `/tracks/:trackId/comments/edit`
    * `CommentForm`

***

* `/tracks/new`
  * `TrackForm`