**HTML**
---
* `GET / StaticPagesController#root`
**API Endpoints**
---
**`users`**
* `POST /api/users - sign up`
* `GET /api/users/:user_id - get extra user information`

**`session`**
* `POST /api/session - log in`
* `DELETE /api/session - log out`

**`posts`**
* `GET /api/posts - return relevant posts`
* `POST /api/posts - create a new post`
* `PATCH /api/posts/:postId - update a post`
* `DELETE /api/posts/:postId - delete a post`

**`likes`**
* `POST /api/posts/:post_id/likes - like a post`
* `DELETE /api/likes - unlike a post`

**`comment`**
* `POST /api/posts/:post_id/comments - creates a comment under a post`
* `GET /api/posts/:post_id/comments - returns relevant comments for a post`