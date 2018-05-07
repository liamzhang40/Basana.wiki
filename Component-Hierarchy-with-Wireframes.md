## Functional Component Hierarchy
* `Root`
  * App
    * SideNavBar
    * SplashNavBar
    * TopNavBar
    * MainPage
    * Footer

## SplashNavBar
* Route: `/#`
* State: NA
* Components: 
  * `userFormContainer` + `userForm` (Modal)
    * Route: NA
    * State: `errors.signup`, `ui`
    * Link to `/#/login`
  * `sessionFormContainer` + `SessionForm` (Modal)
    * Route: NA
    * State: `errors.login`, `ui`
    * Link to `/#/signup`

## SideNavBar
* Route: `/#/dashboard`
* State: `projects`, `teams`, `users`
* Components: 
  * `createProjectFromContainer` + `projectForm`
  * `projectIndex`
     * `projectIndexItem`
  * `addTeamMemberFormContainer` + `teamMemberForm`
  * `teamMemberIndex`
     * `teamMemberIndexItem`

## TopNavBar
* Route: `/#/dashboard`
* State: `projects`, `teams`, `session`
* Components: 
  * `createProjectFromContainer` + `projectForm`
  * `addTeamMemberFormContainer` + `teamMemberForm`

## TasksSearch
* taskSearchIndexContainer + taskSearchIndex
  * Route: `/#/dashboard`
  * State: `ui`
  * Components:
    * TaskSearchIndexItem