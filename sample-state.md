# State

```JavaScript { 
  entities: {
    spots: {
      1: {
        id: 1,
        title: 'Schloss Tarasp',
        description:'gorgeous castle in Switzerland',
        price: $900,
        is_wifi: true,
        country: 'Switzerland'
        reviews: {
          1:{
            id:1,
            room_id: 13,
            comment: "great", 
          } 
     },    

    users: {
      11: {
        id: 11,
        username: "princess",
        img_url: "kkk.png",
        booking: {
          id: 1,
          room_id: 13, 
        }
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