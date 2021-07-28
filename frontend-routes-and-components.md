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
   + `NavBar`
+ `/app/home`
   + `ConversationsSidebar`

+ `/app/home/conversations/:conversation_id`
   + `Conversation`
+ `/app/servers/:server_id`
   + `Server`
      + `TextChannelSidebar`
      + `MemberSidebar`
+ `/app/servers/:server_id/text_channels/:text_channel_id`
   + `TextChannel`