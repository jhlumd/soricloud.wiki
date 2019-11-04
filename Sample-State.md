```javascript
const sample = {
    entities: {
        users: {
            1: {
                id: 1,
                username: "ericprydz",
                email: "ericprydz@gmail.com",
                uploadedTrackIds: [1, 2, 4],
             /* ---authoredCommentIds: [],
                ---receivedCommentViaTrackIds: [] */
            },
            2: {
                id: 2,
                username: "jaehyuk",
                email: "jaehyuk@gmail.com",
                uploadedTrackIds: [3],
                ---authoredCommentIds: [],
                ---receivedCommentViaTrackIds: []
            }
        },
        tracks: {
            1: {
                id: 1,
                title: "Terminal 5",
                genre: "electronic",
                description: "description description",
                length: 529,
                userId: 1,
                receivedCommentIds: [1, 2],
                createdAt: "DateTime"
            },
            2: {
                id: 2,
                title: "The Escort",
                genre: "electronic",
                description: "description description",
                length: 445,
                userId: 1,
                receivedCommentIds: [3, 4, 5],
                createdAt: "DateTime"
            },
            3: {
                id: 3,
                title: "My First Track",
                genre: "rock",
                description: "description description",
                length: 245,
                userId: 2,
                receivedCommentIds: [6],
                createdAt: "DateTime"
            }
        },
        comments: {
            1: {
                id: 1,
                body: "Guess where this track got its title?",
                timestamp: 34,
                trackId: 1,
                userId: 1,
                createdAt: "DateTime",
                updatedAt: "DateTime"
            },
            2: {
                id: 2,
                body: "This is the venue in NYC you first played out this track!",
                timestamp: 34,
                trackId: 1,
                userId: 2,
                createdAt: "DateTime",
                updatedAt: "DateTime"
            }
        }
    },
    errors: {
        sessionErrors: ["Invalid username/password combination."],
        trackFormErrors: ["Track title cannot be blank."],
        commentFormErrors: ["Comment body cannot be blank."]
    },
    session: {
        currentUserId: 2
    },
    ui: {
        loading: false,
        ---sorting: "what is sorting strategies for lists?",
        ---pagination: "what is this?"
    }
};
```