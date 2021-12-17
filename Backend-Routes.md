# Backend routes

## HTML Endpoints

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* GET /api/users/:id - returns user's profile page containing, their name, bio, blogs they write and blogs they subscribe to.
* GET /api/users/:blogs - returns a list of a user's blogs
* POST /api/users - creates a new user and returns new user's show page
* PATCH /api/users/:id - edit user's info if user is logged in
* DELETE /api/users/:id - user can delete his account when logged in
* GET /api/users/search - custom route, used with a query string, returns users matching a search for the search suggestions and people tab of the search

### `blogs`


### `posts` 

### `comments`






