##  HTML
* `GET` / `StaticPagesController#root`
##  API Endpoints
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## users
* `GET /api/users` - returns the user information 
* `POST /api/users` - sign up
## spots
* `GET /api/spots` - returns all spots
* `GET /api/spots/:id` - returns spot by id
* `POST /api/spots` - creates a spot
* `PATCH /api/spots/:id` - edit a spot
* `DELETE /api/spots/:id` -delete a spot
## bookings
* `GET /api/users/:id/bookings` - returns all bookings of a user
* `GET /api/users/:id/bookings/:id` - returns a booking by id of a user
* `POST /api/users/:id/bookings` - creates a booking by a user
* `DELETE /api/user/:id/bookings/:id` -delete a booking bu a user
## reviews
* `POST /api/users/:id/reviews` - creates a review by a user
* `PATCH /api/users/:id/reviews/:id` - edit a review by id of a user
* `DELETE /api/users/:id/reviews/:id` - delete a review by id of a user
