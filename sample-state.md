``` javascript
{
	entities: {
		users: {
                    1: {
                        id: 1,
                        username: "user_qwe",
                        usernameId: "1234",
                        email: "example@hotmail.com",
                        avatar: "url"
                    },
                    2: {
                        id: 2,
                        username: "reckful",
                        usernameId: "1174",
                        email: "best_rogue@gmail.com",
                        avatar: "url"
                    }
                },
		servers: {
                    1: {
                        id: 1,
                        name: "123 server :)",
                        image: "url",
                        ownerId: 1,
                    },
                    2: {
                        id: 2,
                        name: "hey im mvp",
                        image: "url",
                        ownerId: 2
                    },
                    3: {
                        id: 3,
                        name: "SoloQueue",
                        image: "url",
                        ownerId: 1
                    }
                },
		textChannels: {
                    1: {
                        id: 1,
                        name: "only channel",
                        serverId: 1
                    },
                    2: {
                        id: 2,
                        name: "raiding",
                        serverId: 3
                    },
                    3: {
                        id: 3,
                        name: "arena",
                        serverId: 3
                    },
                    4: {
                        id: 4,
                        name: "talbadar's strategem",
                        serverId: 2
                    }
                },
		messages: {
                    1: {
                        id: 1,
                        body: "123 only message",
                        authorId: 1,
                        messageableType: "textChannel",
                        messageableId: 1
                    },
                    2: {
                        id: 2,
                        body: "yo",
                        authorId: 2,
                        messageableType: "conversation",
                        messageableId: 1
                    },
                },
		memberships: {
                    1: {
                        id: 1,
                        userId: 1,
                        serverId: 2
                    },
                    2: {
                        id: 2,
                        userId: 2,
                        serverId: 1
                    },
                    3: {
                        id: 3,
                        userId: 2,
                        serverId: 3
                    },
                },
		conversations: {
                    1: {
                        id: 1,
                        user1Id: 1,
                        user2Id: 2
                    }
                }
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}
}
```