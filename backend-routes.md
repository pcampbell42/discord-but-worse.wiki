# HTML
+ `GET / StaticPagesController#root` - root view

# API Endpoints:
### `users`
+ `GET /api/users/:id` - get servers, conversations, other users in these conversations for a specified user (current user)
+ `POST /api/users` - sign up
 
### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `servers`
+ `GET /api/servers` - get all servers to display on home page
+ `GET /api/servers/:id` - get info for a server + all memberships / users + all text channels in that server
+ `POST /api/servers` - create a server
+ `PATCH /api/servers/:id` - update a server (name, image)
+ `DELETE /api/servers/:id` - delete a server

### `text_channels`
+ `GET /api/text_channels/:id` - get a text_channel's info + all messages for that channel
+ `POST /api/text_channels` - create a text channel
+ `DELETE /api/text_channels/:id` - delete a text channel

### `messages`
+ `POST /api/messages` - post a message
+ `PATCH /api/messages/:id` - edit a message
+ `DELETE /api/messages/:id` - delete a message

### `memberships`
+ `POST /api/memberships` - create a membership when joining a server (note: sends back membership info AND basic server info to store)
+ `DELETE /api/memberships/:id` - delete a membership when leaving a server (note: sends back server id to remove from state?)

### `conversations`
+ `GET /api/conversations/:id` - get a conversations info + all messages for that convo
+ `POST /api/conversations` - create a new conversation (note: sends back conversation info AND basic user info to store)