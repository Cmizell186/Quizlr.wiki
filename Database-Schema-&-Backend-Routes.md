## DB Schema made through DrawSQL

![quizletclone-db](https://user-images.githubusercontent.com/90157662/167668835-4ca96c94-4894-46dc-b8ae-d1df1b5d856b.png)


## Backend Routes

### Users
`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs up a new user

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Subjects
`GET /api/subjects`
* Gets a list of all subjects

`GET/api/subjects/:id`
* Gets list of all Quizzes under specific Subject

`POST /api/subjects/:id`
* Creates new Quiz under specific Subject

### Quizzes
`GET /api/quiz`
* Gets list of all Quizzes

`GET /api/quiz/:id`
* Gets specific Quiz

`PUT /api/quiz/:id`
* Edits specific Quiz

`DELETE /api/quiz/:id`
* Deletes specific Quiz

### Flash Cards

`GET /api/quiz/:id`
* Gets all Flash Cards under specific quiz

`POST /api/quiz/:id`
* Post new Flash Card under specific quiz

`PUT /api/quiz/:id/flashcard/:id`
* Edit specific Flash Card

`DELETE /api/quiz/:id/flashcard/:id`
* Delete specific Flash Card

### Study Sets
`GET /api/studyset`
* Gets a list of all Study Sets

`GET /api/studyset/:id`
* Gets information on specific Study Set

`POST /api/studyset`
* Creates a new Study Set

`DELETE /api/studyset/:id`
* Deletes specific Study Set

`DELETE /api/studyset/:id/quiz/:id`
* Deletes specific Quiz of Study Set




