# State

```JavaScript { 
  entities: {
    spots: {
      1: {
        id: 1,
        title: 'Schloss Tarasp',
        description:'gorgeous castle in Switzerland',
        price: $900,
        isWifi: true,
        country: 'Switzerland'
        reviewIds: [1,3,6,9],
        photoIds:[2,5,6],
        bookingIds:[3,5]
        }
     },    

    users: {
      11: {
        id: 11,
        username: "princess",
        imgUrl: "kkk.png",
        bookingIds: [3,4]
      },
    },
    review:{
        2: {
           id: 2,
           userId: 3,
           castleId: 3
           comment:"Great",
           location: 5,
           numReviewers: 2,
           }
    }
    booking:{
      10: {
        id: 10,
        userId: 12,
        castleId: 1,
        startdate: '02/01/2018',
        enddate: '02/18/2018'
        days:18
        pricePerDay:$500,
        num_guests: 5, 
      }
    }
 }
    
  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    ReviewForm: ["body cannot be blank"],
  },

  session: {
    current_user: {userId: 57,
                   username: "",
                   img_url: "",
                   }
  }
}