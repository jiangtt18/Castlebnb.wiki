# State

```JavaScript { 
  entities: {
    rooms: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        author_id: 11,
        likes: 12,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
     
    },
    users: {
      11: {
        id: 11,
        username: "",
        img_url: ""
      },
    },
    bookings: {
      1: {}
    },
    reviews: {
      1:{}
    },
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["body cannot be blank"],
  },

  session: {
    id: 57,
    username: "",
    img_url: ""
  }
}