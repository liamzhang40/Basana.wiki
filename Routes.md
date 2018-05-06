# **Frontend Routes**
* `#/` - frontpage
* `#/login`
* `#/signup`
* `#/dashboard` - homepage
* `#/dashboard/users/:userId` - team members in one team
* `#/dashboard/projects/:projectId` - projects created by current user
* `#/dashboard/tasks/:taskId` - tasks that belong to a project
* `#/dashboard/teams/:teamId` - teams that current user belongs

***

# **Backend Routes**
### HTML 
* `GET /` `StaticPagesController#root`
### API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/user/:id` - returns the users info of displayed team
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `teams`
* `GET /api/teams`
* `GET /api/teams/:id` - returns team of given id
* `POST /api/teams` - creates a new team
* `PATCH /api/teams/:id` - edit a team
* `DELETE /api/teams/:id` - delete a team
### `projects`
* `GET /api/projects`
* `GET /api/projects/:id`
* `POST /api/projects`
* `PATCH /api/projects/:id`
* `DELETE /api/projects/:id`
### `tasks`
* `GET /api/tasks`
* `GET /api/tasks/:id`
* `POST /api/tasks`
* `PATCH /api/tasks/:id`
* `DELETE /api/tasks/:id`
