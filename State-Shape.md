```javascript
state = {
    users: {
        userId: {
            username: '...',
            profileImg: '...',
            notifications: {
                likes: [],
                comments: [],
                follows: []
            }
        },
    },
    feed: { // filtered for only posts of users followed
      posts: {
        postId: {
            userId: {
                username: '...',
                profileImg: '...',
            },
            caption: '...',
            likers: ['userIds of likers'],
            comments: {
                commentId: {
                    content: '',
                    userId: '',
                    createdAt: '',
                },
            }
        },
    },
    },
    profile: {
        userId: {
            username: '...',
            profileImg: '...',
            bio: '...'
        },
        followers: ['userIds of followers'],
        follows: ['userIds of follows'],
        posts: {
            postId: {
                userId: {
                    username: '...',
                    profileImg: '...',
                },
                caption: '...',
                likers: ['userIds of likers'],
                comments: {
                    commentId: {
                        content: '',
                        userId: '',
                        createdAt: '',
                    },
                }
            },
        }
    }
}
```