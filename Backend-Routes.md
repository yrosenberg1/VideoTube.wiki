# Backend Routes

 ## HTML
* `GET / StaticPagesController#root`
 
 ## API Endpoints
### `users`
* ` GET /api/users` -- returns user information of watched videos, likes, comments, and uploaded videos of user if user is searched.

* ` POST /api/users ` -- sign up user.

### `session`
* ` POST /api/session ` -- logs-in user.
* ` DELETE /api/session ` -- logs-out user.

### ` videos `
* ` GET /api/videos ` -- gets list of videos.
* ` GET /api/videos/:id ` -- gets specific videos if selected.
* ` POST /api/videos ` -- creates a video.
* ` DELETE /api/videos/:id ` -- removes a user's uploaded video.

### ` comments `

* ` GET /api/comments ` -- gets comments on a video.
* ` POST /api/comments ` -- creates a comment.
* ` PATCH /api/comments/:id ` -- edits a comment.
* ` DELETE /api/comments/:id ` -- deletes a comment.

### ` likes `
* `POST /api/likes ` -- like a video.
* ` DELETE /api/likes/:id ` -- deletes a like.




