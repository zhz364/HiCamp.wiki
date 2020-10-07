``` js
{
    entities: {
         users:{
             1:{
                id: 1,
                firstName: "Z",
                lastName: "Z",
                username: "zhz364",
                email: "zhz364@ucsd.edu",
                zip: 12345,
              },
             2:{
                id: 2,
                firstName: "C",
                lastName: "C",
                username: "chc364",
                email: "chc364@ucsd.edu",
                zip: 54321,
              }
         },
         spots:{
              1:{
                 id: 1,
                 name: "Galaxy",
                 price: 0,
                 address: "The north pole",
                 type： "Glamping",
                 imageUrl: "https://www.uvm.edu/uvmnews/news/north-pole-was-here",
                 description: "Be nice to Polar bears",
                 longitude: 90.0000,
                 latitude: 135.0000,
                 capacity: 9,
              }
         },
         bookings:{
                 9:{
                    id: 9,
                    useId: 1,
                    spotId: 1,
                    checkInDate: "01/01/2020",
                    checkOutDate: "01/01/2021",
                    totalPrice: 0,
                    numberOfGuest: 2,
                 }
         },
         reviews:{
                1:{
                    id:1,
                    userId: 2,
                    spotId: 1,
                    body: "pole bears are cute!!",
                    rating: 5,
                },
                2:{
                    id:2,
                    userId: 1,
                    spotId: 1,
                    body: "+1",
                    rating: 5,
                }
         },
         ui: {
             loading: true/false
         },
         errors: {
              login: ["Incorrect username/password combination"],
              chirpForm: ["Chirp body cannot be blank"],
         },
         session: { currentUserId: 25 }
   }
}
```