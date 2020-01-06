**HTML**
---
* `GET / StaticPagesController#root`
**API Endpoints**
---
**`users`**
* `POST /api/users - sign up`
* `GET /api/users/:userId - get extra user information`

**`session`**
* `POST /api/session - log in`
* `DELETE /api/session - log out`

**`posts`**
* `GET /api/posts - return relevant posts`
* `POST /api/posts - create a new post`

**`likes`**
* `POST /api/posts/:postId/likes - like a post`
* `DELETE /api/posts/:postId/likes - unlike a post`

**`comment`**
* `POST /api/posts/:postId/comments - creates a comment under a post`
* `GET /api/posts/:postId/comments - returns relevant comments for a post`