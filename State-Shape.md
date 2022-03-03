```javascript
state = {
    users: {
        userId: {
            username: '...',
            profileImg: '...',
        },
    },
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
    feed: { // filtered for only posts of users followed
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