### HTML
* GET /   StaticPagesController#root

### Users
* POST /api/users  -- Sign Up
* GET /api/users/:id  -- User Show
* DELETE /api/users/:id  -- Delete User

### Session
* POST /api/session  -- Log In
* DELETE /api/session  -- Log Out

### Reviews
* GET /api/business/:business_id/review  -- Business Reviews Index
* POST /api/business/:business_id/review -- New Business Review
* GET /api/business/:business_id/review/:id  -- Business Review Show

### Business
* GET /api/business  -- Business Index
* POST /api/business  -- Create Business
* GET /api/business/:id  -- Business Show

### Dishes
* GET api/business/:business_id/dishes -- Business Dishes Index
* POST api/business/:business_id/dishes -- Create Business Dish
* GET /api/business/:business_id/dishes/:id -- Show Dish