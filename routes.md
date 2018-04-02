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

### API EndPoints

### users
* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up 

### bookings

* GET /api/bookings -fetches relevant bookings
* GET /api/bookings/:id - fetches one booking
* POST /api/bookings/new -creates a new booking
* PATCH /api/bookings/:id -edit a booking
* DELETE /api/bookings/:id -delete a booking

## rooms 
* GET /api/rooms -fetch all rooms
* GET /api/rooms/:id -fetch one room