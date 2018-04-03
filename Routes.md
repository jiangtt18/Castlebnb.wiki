# Routes

### FrontEnd
* /login
* /signup
* /home -  homepage
* /rooms/room_id - room show page
* /users/:userId - user profile
* /rooms/new - create a booking
* /booking/:booking_id - booking show
* /booking/:bookingId/edit -booking edit page

## API EndPoints

### Users
* POST /api/users - sign up 
* PATCH /api/users - update users info

### Bookings

* GET /api/bookings -fetches relevant bookings
* GET /api/bookings/:id - fetches one booking
* POST /api/bookings -creates a new booking
* PATCH /api/bookings/:id -edit a booking
* DELETE /api/bookings/:id -delete a booking

### Spots 
* GET /api/spots -fetch all spots
* GET /api/spots/:id -show one specific spot
* POST /api/spots - host can create spot

### Reviews
* GET /api/reviews -fetches relevant reviews
* POST /api/reviews -creates a new review
* PATCH /api/reviews/:id -edit a review
* DELETE /api/reviews/:id -delete a review

### Session 
* POST /api/session -Sign In 
* DELETE /api/session/ - Sign out

###  Root (HTML)
* root "static_pages"