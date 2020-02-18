**Backend Routes**
------
### `users`
**Route** | **Description** 
--- | --- 
`GET /api/users/:id` | show users profile
`POST /api/users` | sign up/create new user

------
### `session`
**Route** | **Description** 
--- | --- 
`POST /api/session` | login
`DELETE /api/session` | logout

------
### `photos`
**Route** | **Description** 
--- | --- 
`GET /api/photos` | show all photos
`GET /api/photos/:id` | show photo by ID
`POST /api/photos` | create/upload photo
`PATCH /api/photos/:id` | update/edit photo
`DELETE /api/photos/:id` | delete a photo
`GET /api/users/:user_id/photos` | show photos for a given user

------
### `comments`
**Route** | **Description** 
--- | --- 
`POST /api/photos/:photo_id/comments` | create comment
`PATCH /api/comments/:id` | edit comment
`DELETE /api/comments/:id` | delete comment