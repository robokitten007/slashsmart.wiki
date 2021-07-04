### Organization for Frontend Components:
- `Root`
  - `App`
    - `navBar`
      - when not logged in: display website logo and links to signup and login
      - when logged in: display website logo linking to `DashBoard`component and user icon linking to `logout`

    - `LeftSideBar`: persists only when logged-in
       - `DashBoard`, pointing to `/dashboard`
       - `all expenses`, pointing to `/all`
       - `FriendForm`
       - `FriendIndex`
         -  `FriendIndexItem`
        
    - `RightSideBar`: persists only when logged-in
      - `BalanceShow`
    - [Main]


The following routes will be defined in `App`, rendering components as `Main` in the above. 

### when not logged in:
- `/`
  - `Splash`
- `/signup`
    - `SessionForm`
- `/login`
    - `SessionForm`

### when logged in:

- `/dashboard`
   - `BillForm`
   - `FriendIndex`
   - `BalanceShow`
     
- `/all`
    - `BillForm`
    - `BillIndex`
      - `BillIndexItem`
        - `CommentForm`
          - `CommentIndex`
          - `CommentIndexItem`

- `/friends/:friend_id`
    - `FriendDetails`
    - `BillForm`
    - `BillIndex`
      - `BillIndexItem`
        - `CommentForm`
        - `CommentIndex`
          - `CommentIndexItem`


