``` jbuilder
{
   entities: {
    users: {
      1: {
        id: 1,
        name: "bluebird",
        email: "david_long@gmail.com",
      },
    
     18: {
        id: 18,
        name: "waters",
      },

    friendships: {
      10: {
        id: 1,
        userId: 1,
        friendId: 18,
      },

    bills: {
      1: {
        id: 1,
        description: "dinner",
        category: "food",
        amount: 40,
        amountPaid: 30, 
        authorId: 1,
        partnerId: 18,
        notes: 'tuesday night out',
        createdAt: "2021-06-10T15:13:50.170Z"
     },

    comments: {
            1: {
                id:1,
                autorId: 1,
                transactionId: 1,
                body: 'will pay in a week',
                createdAt: "2021-06-10T15:13:50.170Z"
              },
      ui: {
 
        modal: "addexpense"
    },
    session: { currentUserId: 1},
    errors: {
        login: [":( something went wrong"],
        bill: ["please input the amount", "negatives not allowed" ]
    }

```