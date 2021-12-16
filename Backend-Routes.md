# Backend routes

## HTML Endpoints

* `GET / StaticPagesController#root`

## API Endpoints

* `users`

* GET /api/meows/:meow_id/users returns list of users that liked a particular meow
* GET /api/replies/:reply_id/users returns list of users that liked a particular reply
* GET /api/users/:id - returns details of a single user, their meows, and their followed users and followers for the user's profile page
* POST /api/users - sign up a new user, returns current user information (the new user)
* PATCH /api/users/:id - edit a user (only when id is current user)
* GET /api/users/search - custom route, used with a query string, returns users matching a search for the search suggestions and people tab of the search 





