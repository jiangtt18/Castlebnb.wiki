# Components

* Root
  - App
    - <Code>NavBar
    - <Code>MainPage
    - <Code>Footer </Code>
 
## NavBar

* NavBar
  - Components
    - <Code>SessionButtonsContainer + SessionButtons</Code>
       - <Code>state: session</Code>
    - <Code>Search Bar </Code>

## Spots
  - <Code> SpotsIndexContainer + SpotsIndex</Code>
    - Route: <Code>/#/home</Code>
    - state: <Code>spots users</Code>
    - Components
      - <Code>Spots Index Items </Code>
        - state: <Code>spots[:id] users[:id]/Code>

  - <Code>SpotShowContainer + SpotShow</Code>
     - Route: <Code>/#/spots/:spotId</Code>
     - State: <Code>spots[:id], users[:id]</Code>

  -  <Code>ProfileIndexContainer +  SpotsIndex</Code>
     - Route: <Code>/#/users/:userId</Code>
     - State: <Code>spots, users</Code>
     - Components:
       - <Code>SpotIndexItem</Code>
         - State: <Code>spots[:id], users[:id]</Code>
## Booking 
  - <Code>BookingFormContainer + BookingForm</Code>
     - Route: <Code>/#/bookings/new and /#/bookings/:bookingId/edit</Code>
     - State:<Code>errors.BookingForm</Code>
  - <Code>BookingIndexContainer + BookingIndex</Code>
    - Route: <Code>/#/bookings</Code>
    - state: <Code>booking users</Code>
    - Components
      - <Code>Booking Index Items </Code>
        - state: <Code>booking[:id] users[:id]/Code>
## Review 
  - <Code>ReviewFormContainer + ReviewForm</Code>
     - State:<Code>errors.ReviewForm<Code>
  - <Code>ReviewIndexContainer + ReviewIndex</Code>
    - <Code>render under spot show page</Code>
    - Components
      - <Code>Review Index Items </Code>
        


## Session
  - <Code>SessionFormContainer + SessionForm]</Code>
    - Route:  <Code>/#/login and /#/signup]</Code>
    - State:  <Code>errors.login</Code>

## SpotSearch (Or part of Nav?)
  - <Code>SpotSearchIndexContainer + SpotSearchIndex</Code>
    - Route: <Code>/#/</Code>
    - State: <Code>ui</Code>
    - Components:
      - <Code>SpotSearchIndexItem</Code>
      - <Code>State: none </Code>
   