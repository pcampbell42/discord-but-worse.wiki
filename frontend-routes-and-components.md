## Entrypoint
+ `/`
   + `Splash`
+ `/login`
   + `LoginForm`
+ `/signup`
   + `SignupForm`

## Inside App
+ `/app`
   + `ServersSidebar`
   + `ConversationsSidebar`
   + `NavBar`
+ `/app/conversations/:conversation_id`
   + `Conversation`
+ `/app/servers/:server_id`
   + `Server`
      + `TextChannelsSidebar`
      + `MembersSidebar`
+ `/app/servers/:serverId/text_channels/:text_channel_id`
   + `TextChannel`