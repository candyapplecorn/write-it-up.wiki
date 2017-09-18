# Sample State
_For stories#show when signed in_

```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: "How to Eat Like a Champion Eater",
        // On the stories#show page, the body would be the entire article
        body: "Champion eaters (the successful ones) have a secret...",
        author_id: 15,
        tags: ["Food", "Sports"],
        likes: 19,
        comments: 3,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false,
        current_user_bookmarked: true
      }
    },
    users: {
      5: {
        username: "Ben Garrison",
        user_id: 5,
        img_url: "https://pbs.twimg.com/media/CkC1RawWEAA3rAN.jpg"
      },
      13: {
        username: "Anna Cloverita",
        user_id: 13,
        img_url: "https://i.pinimg.com/originals/09/be/68/09be68ab4130fdb5bf4dcf7ef0e035d5.jpg"
      },
      215: {
        username: "Garbanzo III",
        user_id: 215,
        img_url: "http://mysticinvestigations.com/images/sasquatch.jpg"
      },
      15: {
        id: 15,
        username: "Godzilla",
        img_url: "https://vignette.wikia.nocookie.net/godzilla/images/9/96/PDVD_017.jpg/revision/latest/scale-to-width-down/250?cb=20111231041808"
      }
    },
    comments: {
      1: {
        comment_id: 1,
        author_id: 5,
        body: "I disagree. The secret is to have a second stomach"
      },
      2: {
        comment_id: 2,
        author_id: 13,
        body: "You forgot to consider the most important factor: salt"
      },
      3: {
        comment_id: 3,
        author_id: 215,
        body: "I could out-eat any of you if the food were Jack Links"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],
    storyForm: [],
  },
  session: {
    currentUser: {
      id: 13,
      username: "vivaldi_archibald",
      img_url: "http://www.auricmedia.net/wp-content/uploads/2013/05/sasquatch-face.jpg"
    }
  }
}
```

_For users#show when signed out_
```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: "How to Eat Like a Champion Eater",
        author_id: 15,
        likes: 19,
        comments: 3,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: true,
        current_user_bookmarked: true
      },
      7: {
        id: 7,
        title: "Why Being Cold Blooded is an Advantage",
        author_id: 15,
        likes: 2,
        comments: 6,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false,
        current_user_bookmarked: false
      }
    },
    users: {
      15: {
        id: 15,
        username: "Godzilla",
        bio: "I enjoy long walks in the beach and dinners on sides of buildings",
        img_url: "https://vignette.wikia.nocookie.net/godzilla/images/9/96/PDVD_017.jpg/revision/latest/scale-to-width-down/250?cb=20111231041808"
      }
    },
    comments: {},
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],
    storyForm: [],
  },
  session: {
    currentUser: {}
  }
}
```
