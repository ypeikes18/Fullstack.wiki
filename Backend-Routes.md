# Backend routes

## HTML Endpoints

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* GET /api/users/:id - returns user's profile page containing, their name, bio, blogs they write and blogs they subscribe to.
* GET /api/replies/:reply_id/users returns list of users that liked a particular reply
* POST /api/users - sign up a new user, returns current user information (the new user)
* PATCH /api/users/:id - edit a user if user is logged in
* GET /api/users/search - custom route, used with a query string, returns users matching a search for the search suggestions and people tab of the search 





