Frontend Routes
The components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.
* `/`
  * `home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/area/new`
  * `AreaForm`
* `/area/:areaId`
  * `AreaShow`
* `/area/:areaId/edit`
  * `AreaForm`
* `/route/new`
  * `RouteForm`
* `/route/:areaId`
  * `RouteShow`
* `/route/:areaId/edit`
  * `RouteForm`
* `/user/:userId`
  * `ProfileComponent`
  * `RouteIndex`
   * `RouteIndexItem`
