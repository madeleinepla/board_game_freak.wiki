# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - show user profile
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update user info
* `DELETE /api/users/:id` - remove user
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `games`
* `GET /api/games` - show all games
* `GET /api/games/:id` - show game
### `lists`
* `GET /api/lists` - show all lists
* `GET /api/lists/:id` - show list
* `POST /api/lists` - create a list
* `PATCH /api/lists/:id` - update a list
* `DELETE /api/lists/:id` -remove a list
### `list_likes`
* `POST /api/list_likes` - like a list
* `DELETE /api/list_likes/:id` - unlike a list
### `list_comments`
* `POST /api/list_comments` - comment on a list
* `DELETE /api/list_comments/:id` - remove a comment on a list
### `list_item_likes`
* `POST /api/list_item_likes` - like a list item
* `DELETE /api/list_item_likes/:id` - unlike a list item
### `list_item_comments`
* `POST /api/list_item_comments` - comment on a list item
* `DELETE /api/list_item_comments/:id` - remove a comment on a list item