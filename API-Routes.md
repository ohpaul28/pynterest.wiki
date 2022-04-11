## User Authentication

* Users can sign up for a new account through a modal.
   > POST /api/users

* Users can log in to an existing account through a modal.
   > POST /api/session

* A user who is currently logged in can choose to log out.
   > DELETE /api/session


## Photos
> Any user, signed in or not, can view the home page to show photos posted in the app.
*     GET    /api/photos
*     GET    /api/photos/:id
*     POST   /api/photos
*     PUT    /api/photos/:id
*     DELETE /api/photos/:id
  

## Comments
* Any user, signed in or not, can see comments but cannot post any and will be prompted to sign in.
   >
   >
   >
   >
   >