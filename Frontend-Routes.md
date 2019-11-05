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
   * Login

* `/signup`
   * Signup

* `/restaurant`
   * RestaurantIndex
      * RestaurantIndexItem

* `/restaurant/:id`
   * RestaurantShow
      * ReviewIndex
         * ReviewIndexItems

* `/business/:id/review/:id`
   * ReviewForm