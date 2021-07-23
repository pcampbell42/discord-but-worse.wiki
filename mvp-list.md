Discord is a social app where users can message each other. They can also join or create servers and talk in text channels within these servers.

### 1. **Heroku (0.5 days)**
### 2. **Entrypoint (2 days)**
   + should have options for create account, login, logout, demo
   + should be simple and nice looking, don't waste time trying to clone everything perfectly
   + button to return to entrypoint once inside discord
### 3. **Servers (2 days)**
   + users can create and delete servers
      + owners can edit server name and image
      + owners can remove other users from their servers
         + bonus: inviting other users to join...?
         + bonus: owner can change their display name in a server
         + bonus: owner can pass ownership of a server to other user
   + bonus: show list of servers and give option to join them?
### 4. **Server Text Channels (2 days)**
   + owners can create and delete text channels within their server
   + server members can view past messages and add messages to each channel
### 5. **Live Chat via Websockets (3 days)**
   + this is the main CRUD feature - users should be able to create messages, edit them, and delete them
   + messages are stored in db upon successful submission, other users can see messages in real time
### 6. **DMs (2 days)**
   + same messaging functionality as before, but now the channel is private and only has 2 members
   + users should be able to select another user and send a dm
   + bonus: group dms
### 7. **README (0.5 days)**