# Routes

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information, (filtered by `data`/`params`)
+ `POST /api/users` - sign up

### `sessions`
+ `POST /api/sessions` - logs the user in
+ `DELETE /api/sessions` - logs the user out

### `stories`
+ `GET /api/stories` - returns relevant stories (filtered by `data`/`params`)
+ `GET /api/stories/:id` - returns story
+ `POST /api/stories` - creates a story
+ `PATCH /api/stories/:id` - edit a story
+ `DELETE /api/stories/:id` - remove a story

### `likes`
+ `POST /api/stories/:story_id/likes` - like a story
+ `DELETE /api/likes/:story_id` - unlike a story

Note: likes does not include a `GET` route because stories will come with their like counts.

### `comments`
+ `GET /api/stories/:story_id/comments` - get all comments for a story
+ `POST /api/stories/:story_id/comments/` - add a comment to the story
+ `DELETE /api/comments/:id` - delete a comment

### `taggings`
+ `POST /api/stories/:story_id/taggings` - add tags to a story
+ `DELETE /api/stories/:story_id/taggings` - remove tags from a story

### `bookmarks`
+ `GET /api/bookmarks` - get current user's bookmarks
+ `POST /api/stories/:story_id/bookmarks` - add a bookmark
+ `DELETE /api/stories/:story_id/bookmarks` - remove a bookmark

### `followings`
+ `GET /api/followings` - get all users current_user is following
+ `POST /api/users/:user_id/followings` - follow a user
+ `DELETE /api/users/:user_id/followings` - unfollow a user

### `search`
+ `GET/api/search` - returns matching results by `params`

---

## Frontend Routes
+ `/` - stories feed, homepage
+ `/login`
+ `/signup`
+ `/users/:userId` - user profile
+ `/stories/new` - create a story
+ `/stories/:story_id/edit` - edit a story
+ `/story/:story_id` - show a story
+ `/search` - show results for search by url `params`
+ `/following` - show followed users
+ `/bookmarks` - show bookmarked stories
