# Functional Component Hierarchy
* `Root`
  * App
    * SplashNavBar
    * SideNavBar
    * TopNavBar
    * MainPage
    * Footer

***


## SplashNavBar
* Route: `/#`
* State: NA
* Components: 
  * `SignupFormContainer` + `SessionForm` (Modal)
    * Route: NA
    * State: `errors.signup`, `ui`
    * Link to `/#/login`
  * `LoginFormContainer` + `SessionForm` (Modal)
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
  * `createProjectFormContainer` + `projectForm` (Modal)
  * `editProjectFormContainer` + `projectForm` (Modal)
  * `createTeamFormContainer` + `teamForm` (Modal)
  * `editTeamFormContainer` + `teamForm` (Modal)
  * `addTeamMemberFormContainer` + `teamMemberForm`
  * `taskSearchIndexContainer` + `taskSearchIndex`
    * Route: `/#/dashboard`
    * State: `ui`
    * Components:
      * TaskSearchIndexItem

## MainPage
* Route: `/#`
* State: `tasks`
* Components:
  * `createTaskFormContainer` + `taskForm`
  * `editTaskFormContainer` + `taskForm`
  * `taskIndex`
    * `taskIndexItem`

## Footer
* Route: `/#`
* State: NA
* Components:
  * placeholder text