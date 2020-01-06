# `users`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `id`     |integer| not null, primary key|
| `username`      | string      |   not null, indexed, unique |
| `email` | string      | not null, indexed, unique |
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`first_name`|string|not null|
|`last_name`|string|not null|
| `created_at` |datetime|not null|
| `modified_at` |datetime|not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
# `likes`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`id`|integer|not null, primary key|
| `liker_id`      |integer| not null, indexed, foreign key|
| `post_id`      | integer |  not null, indexed, foreign key |
|`created_at`|datetime|not null|
|`modified_at`|datetime|not null|
* index on `liker_id`
* index on `post_id`
* liker_id references `users`
* post_id references `posts`
# `followers`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `user_id`      |integer| not null, indexed, foreign key|
| `follow_user_id`      | integer | not null, indexed, foreign key |
* index on `user_id`
* index on `follow_user_id`
* `user_id` references `users`
* `follow_user_id` references `posts`
# `post`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `id`      |integer| primary key, not null|
| `author_id`   |integer| not null, indexed, foreign key|
|`collection_id`|integer|not null, indexed, foreign key
| `title` | string      |   not null |
|`body`|text|Not Null|
|`views`|integer|not null|
| `created_at` |datetime|not null|
| `modified_at` |datetime|not null|
* index on `user_id`
* index on `collection_id`
* `author_id` references `users`
* `collection_id` references `collections`
# `comment`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
|`id`|integer|not null, primary key
| `author_id` |integer| not null, indexed, foreign key|
| `post_id` | integer | not null, indexed, foreign key |
|`body`|text|not null|
| `created_at` |datetime|not null|
| `modified_at` |datetime|not null|
* index on `author_id`
* index on `post_id`
* `author_id` references `users`
* `post_id` references `posts`
# `post_collections`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `collection_id` |integer| not null, indexed, foreign key|
| `post_id` | integer |  not null, indexed, foreign key |
* index on `collection_id`
* index on `post_id`
* `collection_id` references `collections`
* `post_id` references `posts`
# `collection`
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| `id`  |integer| not null|
| `name` | string      | not null, unique, indexed |
|`subtitle`|string|not null|
|`followers`|integer|not null|
* index on `name, unique: true`


