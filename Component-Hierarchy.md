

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
  - <Code> SpotsIndexContainer + FeatureSpotsIndex</Code>
    - Route: <Code>/#/home</Code>
    - Components
      - <Code>FeatureSpotsIndexItems </Code>
        - state: <Code>spots[:id] </Code>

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


## SpotSearch 
  - <Code>SpotSearchContainer + SpotSearchIndex</Code>
    - Route: <Code>/#/search</Code>
    - Components:
      - <Code>SpotSearchIndexItem</Code>
    
   