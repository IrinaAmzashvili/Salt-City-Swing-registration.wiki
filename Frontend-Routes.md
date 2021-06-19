## /signup

### Sign up page
This page displays a signup form.
- GET /signup
- POST /signup

## /
The home page will redirect to the '/classes' page.

## /classes

### Classes Page
This page displays all available, upcoming classes as well as a display banner at the top of the page.
- GET /

### Individual Class Page
This page displays available information for a specific class. If a logged in user chooses to purchase a ticket for the class, a modal will pop up requesting registration information.
- GET /classes/:classId
- POST /classes/:classId/:userId

## /user-profile

### User profile page
This page will display the logged in user's likes and upcoming and past purchased classes.
- GET /user/:userId

### User Account Information page
This page will display the user's personal information that was provided upon creating the account. The user can choose to update their information or delete their account altogether.
- GET /user/:userId/account
- PUT /user/:userId/account
- DELETE /user/:userId/account

## /admin-user

### User Admin page
This page will display all user accounts along with information such as whether or not they are signed up for the newsletter and which classes they have purchased. Only users with admin privileges are authorized to view this page.
- GET /admin-user/:userId