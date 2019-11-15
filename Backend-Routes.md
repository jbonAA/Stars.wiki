## Backend Routes

### HTML
* GET `/`   StaticPagesController#root

### API Endpoints

#### Users
* POST `/api/users`  -- creating a new user

#### Session
* POST `/api/session`  -- creating a new session for existing user
* DELETE `/api/session`  -- closing the current session for existing user

#### Restaurant
* GET `/api/restaurant`  -- return relevant restaurants filtered by data/params
* POST `/api/restaurant`  -- creating a restaurant
* GET `/api/restaurant/:id`  -- return a restaurant's show page

#### Reviews
* GET `/api/restaurant/:restaurant_id/review`  -- index of restaurant reviews
* POST `/api/restaurant/:restaurant_id/review` -- creating a new review for restaurant
* PATCH `/api/restaurant/:restaurant_id/review/:review_id` -- editing a restaurant review
* DELETE `/api/restaurant/:restaurant_id/review/:review_id` -- deleting a restaurant review




