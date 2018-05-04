# **Frontend Routes**
* `/` - frontpage
* `/login`
* `/signup`
* `/dashboard` - homepage
* `/dashboard/users/:userId` - team members in one team
* `/dashboard/projects/:projectId` - projects created by current user
* `/dashboard/tasks/:taskId` - tasks that belong to a project
* `/dashboard/teams/:teamId` - teams that current user belongs

***

# **Backend Routes**
### HTML 
* `GET /` `StaticPagesController#root`
### API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/user/:id` - returns the users info of displayed team (use index or show)
// fire multiple ajax requests or add conditional in index page or controller to return members
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `projects`
* `GET /api/projects`
* `GET /api/projects/:id` - returns projects of given id (use index or show)
* `POST /api/projects` - creates a new project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project
