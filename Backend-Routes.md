## HTML
* `GET / StaticPagesController#root`

***

## API Endpoints
### `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

### `pins`
* `GET /api/pins/:id` - returns the pin information for the View Pin feature
* `POST /api/pins` - creates a new pin
* `PATCH /api/pins/:id` - edit a pin
* `GET /api/pins` - returns relevant pins (filtered by data/params)

### `boards`
* `GET /api/boards` - returns all user's boards
* `GET /api/boards/:id` - returns a board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board

### `board_follows`
* `POST /api/board_follows` - follow a board
* `DELETE /api/board_follows/:id` - unfollow a board

### `user_follows`
* `POST /api/user_follows` - follow a board
* `DELETE /api/user_follows/:id` - unfollow a board

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out