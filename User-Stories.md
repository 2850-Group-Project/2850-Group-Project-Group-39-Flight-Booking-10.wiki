# User Stories

## US1 - Search Flights

As a user,  
I want to search for flights using departure, destination, date, and passenger number,  
So that I can see available travel options.

### Acceptance Criteria

- User must enter departure and destination.
- Date cannot be in the past.
- Passenger number must be at least 1.
- Results display matching flights.
- If no flights exist, show message: "No flights available."


## US2 - Validate Search Inputs

As a user,  
I want invalid inputs to be detected before submission,  
So that I do not encounter system errors.

### Acceptance Criteria

- Empty fields trigger validation error.
- Invalid dates rejected.
- System prevents form submission if validation fails.



## US3 - Select Flight

As a user,  
I want to select a flight from search results,  
So that I can proceed to booking.

### Acceptance Criteria

- Selected flight details displayed clearly.
- User can confirm selection.
- Flight selection persists throughout booking.
- User can return to search without losing previous context.



## US4 - Enter Passenger Details

As a user,  
I want to enter passenger name and email,  
So that the reservation is correctly recorded.

### Acceptance Criteria

- Name cannot be empty.
- Email must follow valid format.
- Multiple passengers supported.


## US5 - Simulated Payment

As a user,  
I want to confirm payment securely,  
So that my booking is completed.

### Acceptance Criteria

- Payment simulation confirmation shown.
- Booking stored in database.
- Confirmation page displayed.


## US6 - View Booking

As a user,  
I want to review my booking details,  
So that I can confirm my reservation information.

### Acceptance Criteria

- Booking retrievable by email.
- All details displayed correctly.


## US7 - Modify or Cancel Booking

As a user,
I want to cancel my booking,
So that I can manage changes to my travel plans.

### Acceptance Criteria

- User can only cancel their own booking.
- Booking status updated to: "cancelled".
- Seat availability freed to be taken up by other passenger tickets.
- User has to confirm cancellation before cancelling. 

## US8 - View Loyalty Points

As a user,
I want to view my loyalty points balance and transaction history,
So that I can understand how my points are earned and spent.

### Acceptance Criteria

- User can view current points balance.
- User can view list of points transactions.
- Each transaction show points earned/spent and a description linked to a booking.
- Points earned are distinguished from points spent. 