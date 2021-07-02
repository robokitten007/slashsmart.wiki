# Backend Routes
## HTML
- `GET/` `StaticPagesController#root`
## API Endpoints
### users
- `POST /api/users` - signup
### friends
- `GET /api/friends/:id`- all bills history with this particular friend.
- `POST /api/friends` - send an invite to a friend
- `DESTROY /api/friends/:id` - delete a friend and bills relating to this friend
### session
- `POST /api/session` - login
- `DELETE /api/session` - logout
### bills
- `GET /api/bills`- list of all bills
- `GET /api/bills/:id` - get details of a particular bill, including related comments
- `POST /api/bills` - create a single bill
- `PATCH /api/bills/:id` - edit a single bill
- `DELETE /api/bills/:id` - delete a single bill and comments associated with it
### comments
- `POST /api/comments` - create a comment
- `DELETE api/comments/:id` - delete a comment (only comments written by the login user) 