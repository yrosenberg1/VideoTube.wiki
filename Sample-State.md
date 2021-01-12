```js
{
  entities: {
    users: {
        1: {
          id: 1,
          username: "Bob Loblaw",       
        },
       

    },
    videos: {
         1: {
           id: 1,
           uploaderId: 100,
           title: "Some Video",
        description: "a description of the video.", (optional)
        },
     
    },
    
    comments: {
        1: {
            id: 1,
            videoId: 50,
            commenterId: 25,
            comment: "First comment!", 

        },

        2: {
            id: 2,
            videoId: 75,
            commenterId: 200,
            comment: "Great content!",
        },
    },

  ui: {
    loading: true/false,
    video: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    VideoForm: ["No video selected/ No video title selected."],
  },
  session: { currentUserId: 1 }
}
```