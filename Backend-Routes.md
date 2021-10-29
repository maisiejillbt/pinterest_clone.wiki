## HTML
- `GET/ StaticPagesController#root`

# API Endpoints

## `users`
- `GET /api/users/:user_id` - Gets specified users profile info
- `PATCH /api/users/:user_id` - Edit a specified user's profile
- `POST /api/users` - Create a new user
- `DELETE /api/users/:user_id` - Delete a user

## `boards`
- `GET /api/users/:user_id/boards` - Get all of one users boards
- `GET /api/boards/:board_id` - Get a specified board
- `POST /api/boards` - Create a new board
- `PATCH /api/boards/:board_id` - Edit a board
- `DELETE /api/boards/:board_id` - Delete a board

## `pins`
- `GET /api/users/:user_id/boards/pins` - Get all of one users pins
- `GET /api/pins/:pin_id` - Get specified pin
- `POST /api/pins` - Create a new pin
- `PATCH /api/pins/:pin_id` - Edit a pin 
- `DELETE /api/pins/:pin_id` - Delete a pin

## `pin_boards`
- `POST /api/pin_boards` - Creates a join between pin & board (aka a save)
- `DELETE /api/pin_boards/:id` - Delete the association and remove the pin from the board 

## `session`
- `POST /api/session` - Log a user in
- `DELETE /api/session` - Log a user out

May end up adding Comments/ Likes in the future 