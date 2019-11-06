### Frontend Routes

Components are organized as follows:

* Root
   *  App
       * NavBar
       * Main Component
       * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
   * Splash

* `/login`
   * LoginForm

* `/signup`
   * SignupForm

* `/restaurant`
   * RestaurantIndex
      * RestaurantIndexItem

* `/restaurant/:restaurantId`
   * RestaurantShow
      * ReviewIndex
         * ReviewIndexItems

* `/restaurant/:restaurantId/review/:reviewId`
   * ReviewForm