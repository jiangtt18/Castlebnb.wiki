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
* <code>POST /api/users</code> - sign up 
* <code>PATCH /api/users</code> - update users info

### Bookings

* <code>GET /api/bookings</code> -fetches relevant bookings
* <code>GET /api/bookings/:id</code> - fetches one booking
* <code>POST /api/bookings</code> -creates a new booking
* <code>PATCH /api/bookings/:id</code> -edit a booking
* <code>DELETE /api/bookings/:id</code> -delete a booking

### Spots 
* <code>GET /api/spots</code> -fetch all spots
* <code>GET /api/spots/:id </code>-show one specific spot
* <code>POST /api/spots</code> - host can create spot

### Reviews
* <code>GET /api/reviews</code> -fetches relevant reviews
* <code>POST /api/reviews</code> -creates a new review
* <code>PATCH /api/reviews/:id</code> -edit a review
* <code>DELETE /api/reviews/:id</code> -delete a review

### Session 
* <code>POST /api/session</code> -Sign In 
* <code>DELETE /api/session/ </code>- Sign out

###  Root (HTML)
* <code>root "static_pages"</code>