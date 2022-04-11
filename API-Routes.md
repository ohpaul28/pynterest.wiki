## User Authentication

* Users can sign up for a new account through a modal.
   > POST /api/users

* Users can log in to an existing account through a modal.
   > POST /api/session

* A user who is currently logged in can choose to log out.
   > DELETE /api/session


## Pyns
* Any user, signed in or not, can view the home page to show photos posted in the app.
    > GET    /api/photos <br/>

    > GET    /api/photos/:id <br/>

    > POST   /api/photos <br/>

    > PUT    /api/photos/:id <br/>

    > DELETE /api/photos/:id <br/>

## Boards
* Any user, signed in or not, can view different boards from other users.
    >GET    /api/boards <br/>

    >GET    /api/boards/:id <br/>

    >POST   /api/boards <br/>

    >PUT    /api/boards/:id <br/>

    >DELETE /api/boards/:id <br/>

## Comments
* Any user, signed in or not, can see comments but cannot post any and will be prompted to sign in.
    > GET    /api/comments <br/>

    > GET    /api/comments/:id <br/>

    > POST   /api/comments <br/>

    > PUT    /api/comments <br/>

    > DELETE /api/comments/:id <br/>

## Profile Page
    > GET    /api/users/:id <br/>
    > PUT    /api/users/:id <br/>
