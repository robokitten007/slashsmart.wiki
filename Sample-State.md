``` jbuilder
{
   entities: {
    users: {
      1: {
        id: 1,
        username: "bluebird",
        email: "david_long@gmail.com",
      },
    
     18: {
        id: 18,
        username: "waters",
      },

    friendships: {
      10: {
        id: 1,
        user_id: 1,
        friend_id: 18,
      },

    bills: {
      1: {
        id: 1,
        description: "dinner",
        category: "food",
        amount: 40,
        author_id: 1,
        partner_id: 18,
        notes: 'tuesday night out'
     },

    comments: {
            1: {
                id:1,
                autor_id: 1,
                transaction_id: 1,
                body: 'will pay in a week',
              }
      ui: {
        loading: false,
        modal: "signup" //
    },
    session: { currentUserId: 1},
    errors: {
        login: [":( something went wrong"],
        bill: ["please input the amount", "negatives not allowed" ]
    }

```