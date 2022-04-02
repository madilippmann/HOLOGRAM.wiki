```
const state = {
    session: {
        id: 1,
        handle: 'nick_esqueda_austin',
        firstName: 'nick',
        lastName: 'esqueda',
        email: 'nick@nick.com',
        profileImageURL: 'https://github.com',
        private: false,
    },
    users: {
        2: {
            id: 2,
            handle: 'madi_lipp_the_mann',
            firstName: 'madi',
            lastName: 'lippmann',
            email: 'madi@madi.com',
            profileImageURL: 'https://github2.com',
            private: true,
            follows: {
                1: {
                    userId: 1,
                    firstName: 'Alec',
                    lastName: 'Keeler',
                    handle: 'alec_and_his_chair',
                    profileImageURL: 'https://aws.image.com'
                },
                length: { length: 1 }
            }
            ,
            followers: {
                4: {
                    userId: 4,
                    firstName: 'Alec',
                    lastName: 'Keeler',
                    handle: 'alec_and_his_chair',
                    profileImageURL: 'https://aws.image.com'
                },
                5: {
                    userId: 5,
                    firstName: 'Caleb',
                    lastName: 'Braaten',
                    handle: 'blockchain4babiez',
                    profileImageURL: 'https://aws.image2.com'
                },
                length: { length: 2 }
            }
        }, 
        3: {
            id: 3,
            handle: 'kevin_the_reverse',
            firstName: 'kevlar',
            lastName: 'willpramayo',
            email: 'kev@kev.com',
            profileImageURL: 'https://github3.com',
            private: false
        },
    },
    posts: {
        1: {
            id: 1,
            userId: 1,
            postImageURL: 'https://github4.com',
            caption: 'This is the caption',
            likes: {
                1: {
                    postId: 1,
                    userId: 2
                }, 
                allLikes: [...state.posts[postId].likes]
            },
            comments: {
                 1: {
                     id: 1,
                     postId: 1,
                     userId: 2,
                     content: 'This is the content for comment 1'
                 },
                 2: {
                     id: 2,
                     postId: 1,
                     userId: 3,
                     content: 'This is the content for comment 2'
                 },
                 allComments: [...state.posts[postId].comments]
           },
        },
        2: {
            id: 2,
            userId: 2,
            postImageURL: 'https://github5.com',
            caption: 'This is the caption for post 2',
            likes: {
               3: {
                   postId: 2,
                   userId: 3
               }, 
               allLikes: [...state.posts[postId].likes]
            }
        }
    },
    threads: {
        1: {
            id: 1,
            name: 'thread one',
            threadParticipants: {
                id: 2,
                handle: 'madi_lipp_the_mann',
                firstName: 'madi',
                lastName: 'lippmann',
                profileImageURL: 'https://github2.com'
            },
            messages: [
                {
                    userId: 1,
                    content: 'this is my message',
                    createdAt: '2022-03-30 10:00:00'
                },
                {
                    userId: 1,
                    content: 'this is my second message',
                    createdAt: '2022-03-30 9:00:00'
                }
            ]
        }
    }
}

```


