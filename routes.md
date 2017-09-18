# Routes

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `posts`
+ `GET /api/posts` - return relevant posts (filtered by data/params)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `follows`
+ `GET /api/posts` - return all followees
+ `POST /api/follows` - adds a follower
+ `DELETE /api/posts/:id` - remove a follower 

### `likes`
+ `POST /api/likes` - like a post
+ `DELETE /api/likes` - unlike a post

Note: likes does not include `GET` route because we will have these routes render the `api/posts/show.json.jbuilder` view. See [Sample State](sample state)

***

## Frontend Routes

+ `/login`
+ `/signup`
+ `/feed` - post feed, homepage
+ `/users/:userId` - user profile
+ `/posts/new` - create a post
+ `/posts/:postId` - post show
+ `/posts/:postId/edit` - update a post
