```
{
  entities: {
    properties: {
      1: {
        id: 1,
        name: "house1",
        description: "d1",
        userId: 101,
        imageIds: [10,20]
      },
      2: {
        id: 2,
        name: "house2,
        description: "d2",
        userId: 102,
        imageIds: [30]
      }
    },
    images: {
      10: {
        id: 10,
        imageUrl: "image1",
        propertyId: 1
      },
      20: {
        id: 20,
        imageUrl: "image1",
        propertyId: 1
      },
      30: {
        id: 30,
        imageUrl: "image3",
        propertyId: 3
      }
    },
    users: {
      101: {
        id: 101,
        username: "user101",
        authoredPropertyIds: [1],
        ReviewPropertyIds:[2]       
      },
      102: {
        id: 102,
        username: "user102",
        authoredPropertyIds: [2,3],
        ReviewPropertyIds:[1] 
      }
    },
   bookings: {
      1: {
        id: 1,
        checkinDate: "2/2/2020",
        checkoutDate: "2/4/2020",
        price: 200,
        isCancelled: false,
        propertyId: 1,
        reviewIds:[1,2]
      },
      2: {
        id: 2,
        checkinDate: "2/2/2020",
        checkoutDate: "2/4/2020",
        price: 300,
        isCancelled: false,
        propertyId: 2,
        reviewIds:[3]
      }
    },
    propertyReviews: {
      1: {
        userId: 101,
        propertyId: 3,
      },
      2: {
        userId: 102,
        propertyId: 1,
      }
    }
  },
  transactions: {
      1: {
        id:1
        payeeId: 102
        recieverId: 101,
        bookingId: 2,
        amount: 200
        
      },
      2: {
        id:2
        payeeId: 101
        recieverId: 102,
        bookingId: 1,
        amount: 300
      }
    }
  },

  session: { currentUserId: 101 }
}
```