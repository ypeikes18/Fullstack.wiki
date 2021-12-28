# Backend routes

## HTML Endpoints

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns user's profile page containing, their name, bio, blogs they write and blogs they subscribe to
* `GET /api/blogs/:blog_id/subscriptions` - returns all the subscribers to a blog
* `POST /api/users` - creates a new user and returns new user's show page
* `PATCH /api/users/:id` - edit user's info if user is logged in

### `session`

* `POST /api/session` - logs in
* `DELETE api/session` - logs out

### `blogs`

* `GET /api/blogs/:id` - returns the home page of the blog with the given id
* `POST /api/blogs` - creates a new blog for the logged in user
* `PATCH /api/blogs/:id` - updates the blog with the given id
* `DELETE /api/blogs/:id` - deletes the blog with the given id

Notes:

We don't have a route for user's blogs here since we have that on the user's profile page 

### `posts`

* `GET /api/blogs/:blog_id/posts/:id` - returns the post with the given id
* `POST /api/blogs/:blog_id/posts` - creates a new post in a blog for the logged in user
* `PATCH /api/blogs/:blog_id/posts/:id` - updates the post with the given id
* `DELETE /api/blogs/:blog_id/posts/:id` - deletes the post with the given id

Notes: 

We omit the request for all a blog's posts since that appears on the blog's profile page

### `drafts`

* `GET /api/blogs/:blog_id/drafts/:id` - returns the draft with the given id
* `POST /api/blogs/:blog_id/drafts` - creates a new draft in a blog for the logged in user
* `PATCH /api/blogs/:blog_id/drafts/:id` - updates the draft with the given id
* `DELETE /api/blogs/:blog_id/drafts/:id` - deletes the draft with the given id

### `comments`

* `POST /api/posts/:post_id/comments` - logged in users can comment on a post
* `PATCH /api/comments/:id` - updates the comment with the given id
* `DELETE /api/comments/:id` - deletes the comment with the given id

Notes: 

We leave out the `GET` requests since comment's post displays the comments

### `subscriptions`

* `GET /api/users/user_id/subscriptions` - returns a user's subscriptions
* `POST /api/subscriptions` - creates a new subscription for the logged in user
* `DELETE /api/subscriptions/:id` - deletes the subscription with the given id

### `likes`

* `POST /api/posts/:post_id/likes` - user can like a post
* `DELETE /api/likes/:id` - user can remove a like from a post

Notes: 

Likes will be displayed on the post pages and alongside the titles listed on the blog page. No get requests are required.





