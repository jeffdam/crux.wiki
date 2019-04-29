## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `area`
* `GET /api/area` - returns relevant areas (filtered by data/params)
* `GET /api/area/:id` - returns area
* `POST /api/area` - creates an area
* `PATCH /api/area/:id` - edit an area
* `DELETE /api/area/:id` - remove an area
### `route`
* `GET /api/route` - returns relevant routes (filtered by data/params)
* `GET /api/route/:id` - returns route
* `POST /api/route` - creates a route
* `PATCH /api/route/:id` - edit a route
* `DELETE /api/route/:id` - remove a route

