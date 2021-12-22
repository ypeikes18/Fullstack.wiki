```{
    entities: {
        users: {
            //only 5 has email as he is the current user in this example
            5: {
                id: 5,
                email: harrypotter123@gmail.com,
                name: 'Harry Potter',
                bio: 'hogwarts alumnus, killed voldemort in single combat'
            },

            //bio is included below because it has been viewed by current user 
            10: {
                id: 10,
                name: 'Ron Weasley',
                bio: 'hates spiders',

            },

            15: {
                id: 15,
                name: 'Hermoine Granger',
            }
        },

        blogs: {
            
            3: {
                id: 3,
                authorId: 300,
                title: 'Quick Cooking',
                description: 'Only the most delicious and convenient recipes',
            },

            6: {
                id: 6,
                authorId: 600,
                title: 'Glorious Gardening',
                description: 'A guide to making your garden bloom',
            }
        },
        //liked indicates whether current user has liked a post
        posts: {
            2: {
                id: 2,
                authorId: 200,
                blogId: 2000,
                title: 'How to milk a cow',
                subtitle: 'A complete guide for novice cow milkers',
                body: 'step 1 ......',
                likes: 4,
                liked: true,
                createdAt: '2021-12-22T02:29:07.255Z',
            },

            //current user has not like the post below
            4: {
                id: 4,
                authorId: 400,
                blogId: 4000,
                title: 'Best Books of 2021',
                subtitle: 'The 10 best books of the year',
                body: 'body body ....',
                likes: 16,
                liked: false,
                createdAt: '2021-12-22T02:29:07.255Z',
            }  

        },

        comments: {
            //if comment was a reply it has a parent comment id
            7: {
                id: 7,
                parentComment_id: 49,
                postId: 143,
                body: 'What a great post!'
                createdAt: '2020-12-22T02:29:07.255Z',
            },

            //comment below has no parent comment 
            14: {
                id: 14,
                postId: 286,
                body: 'We shal fight them on the beaches ...'
                createdAt: '2019-12-22T02:29:07.255Z',
            }



        },

        subscriptions: {
            9: {
                id: 9,
                blogId: 81,
                subscriberId: 729,
                createdAt: '2019-10-22T02:29:07.255Z',
            }

            18: {
                id: 18,
                blogId: 162,
                subscriberId: 1458,
                createdAt: '2019-11-22T02:29:07.255Z',
            }

        },

    },

    // modal can be set to false if applicable
    ui: {
        loading: false,
        modal: "login" 
    },

    session: {
        currentUserId: 1
    },

    errors: {
        signUp: ['invalid email'],
        login: ['Incorrect username or password'],
        postSubmit: ['Post must have a title and body']
    }
}```