# USER
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| user_id      |Integer| P.K, Not Null|
| username      | String      |   Unique, Not Null |
| email | String      |    Unique, Not Null |
|password_digest|String|salted password, Not Null|
|first_name|String|Not Null|
|last_name|String|Not Null|
|date_created|TimeStamp|Not Null|
|date_updated|TimeStamp|Not Null|

# LIKES
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| liker_id      |Integer| Not Null|
| post_id      | Integer |  Not Null |

# FOLLOWERS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| user_id      |Integer| Not Null|
| follow_user_id      | Integer |  Not Null |

# POSTS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| post_id      |Integer| P.K, Not Null|
| user_id      |Integer| Not Null|
| image_path      | String      |   N.C. |
| title | String      |   Not Null |
|body|text|Not Null|
|status|String|Values: Publishes, draft, scheduled|
|views|Integer|Not Null|
|date_created|TimeStamp|Not Null|
|date_updated|TimeStamp|Not Null|

# COMMENTS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| commentor_id(uder_id) |Integer| Not Null|
| post_id      | Integer |  Not Null |
|body|Text|Not Null|
|date_created|TimeStamp|Not Null|
|date_updated|TimeStamp|Not Null|

# POST_COLLECTIONS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| collection_id      |Integer| Not Null|
| post_id      | Integer |  Not Null |

# COLLECTIONS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| collection_id      |Integer|  Not Null|
| user_id      |Integer| Not Null|
| image_path      | String      |   N.C. |
| name | String      |   Not Null |
|subtitle|string|Not Null|
|follower|Integer|Not Null|

# USERS_COLLECTIONS
| Column Name        | Data Type           | Constraints  |
| ------------- |:-------------:| -----:|
| collection_id      |Integer| Not Null|
| post_id      | Integer |  Not Null |
