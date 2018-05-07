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
* State: `session`

## SideNavBar
* Route: `/#/dashboard`
* State: `projects`, `teams`, `users`
* Components: 
  * `projectIndex` - `projectIndexItem`
  * `inviteTeamMemberFormContainer` + `inviteTeamMemberForm`
  * `teamMemberIndex` - `teamMemberIndexItem`

## TopNavBar
* Route: '/#/dashboard' 
