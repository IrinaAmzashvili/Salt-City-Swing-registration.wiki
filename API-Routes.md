## Class Categories
All users may view a list of classes with category filters applied such as dance style and level without causing a refresh/redirect.
- GET /api/classes/:category

## Liking classes
A logged in user may add a class to or remove a class from their liked list via a like button without causing a refresh/redirect.
- POST /api/classes/:classId
- DELETE /api/classes/classId

## Users
A logged in user may view a list of their upcoming purchased classes, past purchased classes, and liked classes without causing a refresh/redirect.
- GET /api/user/:userId/likes
- GET /api/user/:userId/tickets
- GET /api/user/:userId/past-tickets