* **Firebase REST API**
    * What operations does the Firebase REST API support?
 + `Get` `Post` `Put` `Delete`
    * Do I need to authenticate with Firebase to read or create data?
+ Yes
    * What format does Firebase expect data to be in?
+ Json Object
  * **Restangular**
    * How do I configure a REST-ful API like Github?
+ `angular.module('your-app', ['restangular']);`
    * How would I request a list of...
      * ...Repos for the class Org?
      * ...Issues for the class Repo?
      * ...Issues for a specific Milestone?
  * **`ngRouter`**
    * How do I define...
      * ...a route for my application with `ngRouter`?
+ `angular.module('app', ['ngRoute']);`
      * ...dynamic pieces (params) to routes?
The parameters for ngRoute are a combination of $location's search() and path()
In case of parameter name collision, `path` params take precedence over `search`
      * ...the template to load for a route?
+ ngView
      * ...the controller to trigger for a route?
+ $routeProvider
    * How do I retrieve...
      * ...the params from a route in a controller?
+ $routParams
      * ...the controller for a route in the view?
+ $route