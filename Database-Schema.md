**Database Schema**
------
### `users`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, unique
`password_digest` | string | not null
`session_token` | string | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username`, unique: true
* index on `session_token`, unique: true

------
### `photos`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`group_id` | index| foreign key
`album_id` | index| foreign key
`title` | string| not null
`description` | string| not null
`date_taken` | datetime | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references user
* group_id references group that photo is in, photo can be in multiple groups, but only once per group
* album_id photos can be in albums

------
### `albums`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`album_name` | string| not null
`description` | string| not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* photostreams are similar to albums but filtered public/private
* user can create albums and albums have photos in them

------
### `galleries`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`photo_id` | index| not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* galleries contain photos/videos that the user "likes" from other users
* user_id references user who gallery belongs to
* photo_id references photos in gallery

------
### `groups`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`photo_id` | index| not null, foreign key
`group_name` | string| not null
`description` | string| not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* users can join groups and add photos?
* groups have photo pools, probably selected by users?
* 2 joins tables, users groups, photos groups

------

**Joins Tables**
------
### `faves`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, foreign key
`photo_id` | index| not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references user that faved a photo
* photo_id references photo that user faved
* faves table joins users and photos through faves

-------
### `people`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | index| not null, unique, foreign key
`following_id` | index| not null, unique, foreign key
`followed_id` | index| not null, unique, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references the current user
* following_id references users that the current user is following
* followed_id references users that follow the current user

------
### `comments`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`comment` | string| not null
`user_id` | index| not null, foreign key
`photo_id` | index| not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null