## https://sde-activity-rec-pws.herokuapp.com/process

  `GET /quotes`  Returns a sport related quote with author.

Success Response:

Code: `200`
Content: Academe, n.: An ancient school where morality and philosophy were taught. Academy, n.: A modern school where football is taught. (Ambrose Bierce)

---

  `POST /user/registration` `[firstname, lastname, email, birthyear]` Saves input data if user is not yet in the database.

Success Response:

Code: `200`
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
  `GET /user/id`  `[firstname, lastname, email, birthyear]` Returns id of given user.

Success Response:

Code: `200`
Content: 11

---

  `GET /recommendation`  `[userId, city]` Returns 5 recommended activities.

Success Response:

Code: `200`
Content: 
```json
[ {
  "itemId" : "41",
  "city" : "Pula",
  "name" : "Forte Village Challenge Sardinia 2018",
  "topic" : "Triathlon",
  "from" : "2018-10-26T22:00:00Z",
  "to" : "2018-10-28T22:59:59Z"
}, {
  "itemId" : "6",
  "city" : "Pula",
  "name" : "Registration - Without Hotel - RELAY",
  "topic" : "Other endurance",
  "from" : "2018-10-26T22:00:00Z",
  "to" : "2018-10-28T22:59:59Z"
}, {
  "itemId" : "71",
  "city" : "Pula",
  "name" : "Registration - Without Hotel - HALF",
  "topic" : "Other endurance",
  "from" : "2018-10-26T22:00:00Z",
  "to" : "2018-10-28T22:59:59Z"
}, {
  "itemId" : "46",
  "city" : "Pula",
  "name" : "Discounted Registration - With 4 Nights at 4* Hotel (FREE Upgrade to 5* until 31/03/18!) - HALF FV",
  "topic" : "Other endurance",
  "from" : "2018-10-26T22:00:00Z",
  "to" : "2018-10-28T22:59:59Z"
}, {
  "itemId" : "72",
  "city" : "Pula",
  "name" : "Discounted Registration - With 3 Nights at 4* Hotel (FREE Upgrade to 5* until 31/03/18!) - HALF FV",
  "topic" : "Other endurance",
  "from" : "2018-10-26T22:00:00Z",
  "to" : "2018-10-28T22:59:59Z"
} ]

```

---

  `POST /user/id`  `[itemId, userId, rating] ` Saves item as user preference and adds rating.

Success Response:

Code: `200`
Content: 31