## https://sde-activity-rec-pws.herokuapp.com/process

  `GET /quotes`  Returns a sport related quote with author.

Success Response:

Code: `200 `
Content: Academe, n.: An ancient school where morality and philosophy were taught. Academy, n.: A modern school where football is taught. (Ambrose Bierce)
---
  `POST /user/registration` `[firstname, lastname, email, birthyear]` Saves input data if user is not yet in the database.

Success Response:

Code: `200 `
Content: 
If registered, 
```
"User is already registered"
```
else creates new user and returns
```
"New user is registered"
```
---
  `GET /user/id`  `[firstname, lastname, email, birthyear] ` Returns id of given user.

Success Response:

Code: `200 `
Content: 11
---
  `GET /recommendation`  `[userId, city] ` Returns 5 recommended activities.

Success Response:

Code: `200 `
Content: TODO
---
  `POST /user/id`  `[itemId, userId, rating] ` Saves item as user preference and adds rating.

Success Response:

Code: `200 `
Content: TODO