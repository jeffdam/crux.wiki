## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `areas`
* `GET /api/areas` - returns relevant areas (filtered by data/params)
* `GET /api/areas/:id` - returns area
* `POST /api/areas` - creates an area
* `PATCH /api/areas/:id` - edit an area
* `DELETE /api/areas/:id` - remove an area
### `routes`
* `GET /api/routes` - returns relevant routes (filtered by data/params)
* `GET /api/routes/:id` - returns route
* `POST /api/routes` - creates a route
* `PATCH /api/routes/:id` - edit a route
* `DELETE /api/routes/:id` - remove a route

