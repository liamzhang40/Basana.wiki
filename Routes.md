# **Frontend Routes**
* `#/` - frontpage (login, signup form)
* `#/dashboard` - homepage
* `#/dashboard/teams/:teamId` current team
* `#/dashboard/teams/new` create team form
* `#/dashboard/teams/:teamId/users/:userId` first team in the team table that has current user
* `#/dashboard/teams/:teamId/projects/:projectId` projects belong to a certain team
* `#/dashboard/teams/:teamId/projects/new` create new project
* `#/dashboard/teams/:teamId/users/:userId/tasks/:taskId` current user's tasks
* `#/dashboard/teams/:teamId/users/:userId/tasks/new` create new task under current user
* `#/dashboard/teams/:teamId/projects/:projectId/tasks/:taskId` current project's tasks
* `#/dashboard/teams/:teamId/projects/:projectId/tasks/new` create new task under a project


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
