# React Component Hierarchy
## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`
## NavBar 
*`NavBar`
  * `Components:`
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
## Session 
*`SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`
## Spots 
*`SpotIndexContainer` + `SpotIndex`
  * Route: `/#/feed`
  * State: `spots`, `users`
  * Components: 
    * `SpotIndexItem`
      * State: `spots[:id]`, `users[:id]`, `ui`
*`SpotShowContainer`
  * Route: `/#/spots/:spotId`
  * State: `spots[:id]`, `users[:id]`, `ui`
  * Components: 
    * `Bookings`
      * State: `spots[:id]`, `users[:id]`, `bookings`, `ui`
*`SpotBookingFormContainer`
  * Route: `/#/spots/:spotId/bookings`
  * State: `spots[:id]`, `users[:id]`, `ui`
## Bookings 
*`BookingsIndexContainer` + `BookingsIndex`
  * Route: `/#/users/users[:id]/feed`
  * State: `bookings`, `users`
  * Components: 
    * `BookingIndexItem`
      * State: `bookings[:id]`, `users[:id]`, `ui`
