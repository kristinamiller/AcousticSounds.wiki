* `Root`
    * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer` - Media Player
      
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/` 
  * TrackIndex 
     * TrackIndexItem
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/users/:userId`
  * UserProfile
* `/tracks/:trackId`
  * TrackShow
  * CommentShow
  * CommentForm
  * DeleteCommentButton
* `/tracks/new`
  * UploadSong
* `/artists/:artistId`
  * Artist show page
