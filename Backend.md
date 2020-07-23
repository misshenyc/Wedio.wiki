## HTML
* `GET /StaticPageController#root`

## API Endpoints
### users
* `GET /api/users` -fetch user info
* `POST /api/users` -sign up
### session
* `POST /api/session` -log in
* `DELETE /api/session` -log out
### video[^1]
* `GET api/videos` -get all the video fitting criteria (e.g. the video a user own)
* `GET api/videos/:id` - get specific video
* `POST api/videos` -create a video
* `DELETE api/videos/:id` -delete a video
### likes[^2]
* `POST api/videos/:video_id/likes` -like a video
* `DELETE api/videos/:video_id/likes` -undo like a video
### comments
* `POST api/videos/comments` -create a comment
* `DELETE api/videos/comments` -delete a comment

[^1] Update video is excluded from scope
[^2] Dislike is excluded from scope
