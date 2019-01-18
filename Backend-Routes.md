# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed messages and for the Message Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `channels`
+ `GET /api/channels` - returns relevant channels
+ `GET /api/channels/:channel_id` - returns channel
+ `DELETE /api/channels/:channel_id` - removes a channel

### `messages`
+ `GET /api/messages` - returns relevant messages (filtered by `data`/`params`)
+ `POST /api/messages` - creates a messages