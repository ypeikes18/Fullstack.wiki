# Backend routes

## HTML Endpoints

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns user's profile page containing, their name, bio, blogs they write and blogs they subscribe to.
* `POST /api/users` - creates a new user and returns new user's show page
* `PATCH /api/users/:id` - edit user's info if user is logged in
* `DELETE /api/users/:id` - user can delete his account when logged in

### `blogs`

* `GET /api/users/:blogs` - returns a list of a user's blogs
* `GET /api/:blogs/:id` - returns the home page of the blog with the given id
* `POST /api/:blogs` - creates a new blog for the logged in user
* `PATCH /api/:blogs/:id` - updates the blog with the given id
* `DELETE /api/:blogs/:id` - deletes the blog with the given id

### `posts`

* `GET /api/:blogs/:posts` - returns the posts in a given blog
* `GET /api/:blogs/:posts/:id` - returns the post with the given id
* `POST /api/:blogs/:posts` - creates a new post for the logged in user
* `PATCH /api/:blogs/:posts/:id` - updates the blog with the given id
* `DELETE /api/:blogs/:posts/:id` - deletes the post with the given id

### `comments`


* `GET /api/:blogs/:posts/:post_id/:comments/:id` - returns the comment with the given id
* `POST /api/:blogs/:posts/:post_id/:comments` - creates a new comment for the logged in user
* `PATCH /api/:blogs/:posts/:post_id/:comments/:id` - updates the comment with the given id
* `DELETE /api/:blogs/:posts/:post_id/:comments/:id` - deletes the comment with the given id





