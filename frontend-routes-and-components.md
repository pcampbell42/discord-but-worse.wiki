## Entrypoint
+ `/`
   + `Splash`
+ `/login`
   + `SessionForm`
+ `/signup`
   + `SessionForm`

## Inside App
+ `/app`
   + `ServersSidebar`
   + `NavBar`
+ `/app/home`
   + `ConversationsSidebar`
+ `/app/home/conversations/:conversation_id`
   + `Conversation`
+ `/app/servers/:server_id`
   + `Server`
      + `TextChannelsSidebar`
      + `MembersSidebar`
+ `/app/servers/:serverId/text_channels/:text_channel_id`
   + `TextChannel`