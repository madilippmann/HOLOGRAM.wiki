## Users
_Unregistered users can signup for an account _
* `POST /signup`

_Registered users can login_
* `POST /login`

_Logged in users can logout_
* `POST /logout`

## Posts
_Users can create, view, edit, and delete posts

* `GET /api/users/:userId/posts/:postId`
* `POST /api/users/:userId/posts`
* `PATCH /api/users/:userId/posts/:postId`
* `DELETE /api/users/:userId/posts/:postId`

## Comments
_Users can create, view, edit, and delete comments

* `GET /api/users/:userId/posts/:postsId/comments`
* `POST /api/users/:userId/posts/:postsId/comments`
* `PATCH /api/users/:userId/posts/:postsId/comments/:commentId`
* `DELETE /api/users/:userId/posts/:postsId/comments/:commentId`

## Likes
_Users can like and unlike posts_
* `GET /api/users/:userId/posts/:postsId/likes`
* `POST /api/users/:userId/posts/:postsId/likes` 
* `DELETE /api/users/:userId/posts/:postsId/likes`

## Follows
_Users can follow and unfollow other users_
* `GET /api/users/:userId/follows`
* `POST /api/users/:userId/follows` 
* `DELETE /api/users/:userId/follows`

## Direct Messages (bonus) FIX
_Users can send messages to other users or groups of users_

### Threads
* `GET /api/users/:userId/threads`
* `GET /api/users/:userId/threads/:threadId`
* `POST /api/users/:userId/threads` 

### Messages
* `GET /api/users/:userId/threads/:threadId/messages`
* `POST /api/users/:userId/threads/:threadId/messages`



## Hashtags (bonus)
_Users can add hashtags to their posts_
* `GET /api/users/:userId/posts/:postId/hashtags`
* `POST /api/users/:userId/posts/:postId/hashtags`
* `PATCH /api/users/:userId/posts/:postId/hashtags/:hashtagId`
* `DELETE /api/users/:userId/posts/:postId/hashtags/:hashtagId`
