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
  * `userFormContainer` + `userForm`
  * `sessionFormContainer` + `SessionForm`
 
## SideNavBar
* Route: `/#/dashboard`
* State: `projects`, `teams`, `users`
* Components: 
  * `createProjectFromContainer` + `project`
  * `projectIndex`
     * `projectIndexItem`
  * `inviteTeamMemberFormContainer` + `inviteTeamMemberForm`
  * `teamMemberIndex`
     * `teamMemberIndexItem`

## TopNavBar
* Route: '/#/dashboard' 
