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
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/1-Homepage-2x.png]]
  * `SignupFormContainer` + `SessionForm` (Modal)
    * Route: NA
    * State: `errors.signup`, `ui`
    * Link to `/#/login`
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/2-Sign-up-2x.png]]
  * `LoginFormContainer` + `SessionForm` (Modal)
    * Route: NA
    * State: `errors.login`, `ui`
    * Link to `/#/signup`
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/3-Log-In-2x.png]]

## SideNavBar
* Route: `/#/dashboard`
* State: `projects`, `teams`, `users`
* Components: 
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/4-Side-nav-bar-2x.png]]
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
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/5-Top-nav-bar-2x.png]]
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
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/6-%20Main-page-2x.png]]
  * `createTaskFormContainer` + `taskForm`
  * `editTaskFormContainer` + `taskForm`
  * `taskIndex`
    * `taskIndexItem`

## Footer
* Route: `/#`
* State: NA
* Components:
[[https://github.com/liamzhang40/Basana/blob/master/basana_wireframe/1-Homepage-2x.png]]
  * placeholder text