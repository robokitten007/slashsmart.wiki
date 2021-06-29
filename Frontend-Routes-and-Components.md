### Organization for Frontend Components:
- `Root`
  - `App`
    - `Dashboard` component 
    - `navBar` component 
    - `LeftSideBar` component 
    - `RightSideBar` component 

The following routes will be defined in `App`, rendering components below `navBar`:
### if not logged in:
- `/`
  - `Splash`
    - `LoginHeader`
    - `SignupPrompt`
- `/signup`
    - `SessionForm`
- `/login`
    - `SessionForm`
- `/dashboard`
    - `Dashboard` middle component, including link to `/friends/:id`
    - `LeftSideBar` left component, including links to `/dashboard`,`/all`, and `friends/:id`
    - `RightSideBar` right component
- `/all`
    - `BillComponent`
    - `BillIndex`
      - `BillIndexItem`

- `/friends/:friend_id`
    - `FriendComponent`
    - `FriendIndex`
      - `FriendIndexItems`

