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

## US9 - User Registration and Login

As a user,  
I want to create an account and log in securely,  
So that my bookings and profile information are linked to me.

### Acceptance Criteria

- User can register with email, password, first name, and last name.
- Password is stored as a hash, not plain text.
- User can log in with valid credentials.
- Invalid login details show an error message.
- Logged-in users have access to booking and profile pages.


## US10 - Select Seats

As a user,  
I want to choose seats for each passenger,  
So that I can control where passengers sit on the flight.

### Acceptance Criteria

- Seat map displays available and unavailable seats.
- User can select one seat per passenger.
- Already assigned seats cannot be selected.
- Seat selection is saved before payment.
- Return flights support separate seat selection.


## US11 - Booking Confirmation

As a user,  
I want to see a confirmation page after payment,  
So that I know my booking has been completed successfully.

### Acceptance Criteria

- Confirmation page displays booking reference.
- Confirmation page displays flight, passenger, and payment summary.
- Booking status is updated to confirmed.
- Loyalty points earned are shown after payment.


## US12 - Submit and Track Complaints

As a user,  
I want to submit complaints and view staff responses,  
So that I can receive support after making a booking.

### Acceptance Criteria

- User can submit a complaint with a type and message.
- Complaint is stored with open status.
- User can view previous complaints.
- Staff responses are visible to the user.
- Unread responses are counted or marked clearly.


## US13 - Staff Authentication

As a staff member,  
I want to register and log in through staff-only pages,  
So that I can access administrative features securely.

### Acceptance Criteria

- Staff can register with email, password, name, and role.
- Staff passwords are hashed.
- Staff login uses a separate staff session.
- Non-staff users cannot access staff pages.
- Invalid staff credentials show an error message.


## US14 - Manage Flights

As a staff member,  
I want to create, update, and delete flights,  
So that flight information remains accurate.

### Acceptance Criteria

- Staff can view existing flights.
- Staff can create a flight with route, times, status, and capacity.
- Staff can edit flight details.
- Staff can delete a flight.
- Invalid flight data is rejected.


## US15 - Manage Bookings

As a staff member,  
I want to search, create, and update bookings,  
So that I can support customers with booking changes.

### Acceptance Criteria

- Staff can view bookings in the staff booking page.
- Staff can search or filter bookings.
- Staff can create a booking for a passenger.
- Staff can update booking status, flight segment, or seat assignment.
- Seat availability updates when assignments change.


## US16 - Respond to Customer Inquiries

As a staff member,  
I want to respond to customer complaints,  
So that customer issues can be handled inside the system.

### Acceptance Criteria

- Staff can view submitted complaints.
- Staff can send a response to a complaint.
- Staff can update complaint status.
- Staff can delete inappropriate or duplicate responses.
- User can see staff responses from their profile complaints page.


## US17 - Accessibility Support

As a user with accessibility needs,  
I want the application to be readable and usable with accessible controls,  
So that I can complete bookings without unnecessary barriers.

### Acceptance Criteria

- Important form fields have visible labels.
- Interactive elements can be reached with keyboard navigation.
- Focus state is visible on links, buttons, and form controls.
- Text contrast is readable.
- Large-font or readability support is available where implemented.
- Error messages are clear and placed near the relevant form.


## US18 - Staff Notifications

As a staff member,  
I want to view and manage notifications,  
So that I can keep track of operational updates.

### Acceptance Criteria

- Staff can view notifications.
- Staff can update notification status.
- Staff can delete notifications.
- Notification changes persist in the database.


## US19 - Booking Change Requests

As a user,  
I want to request a change to an existing booking,  
So that I can ask for a different flight or seat without cancelling the booking.

### Acceptance Criteria

- User can open a change request from their booking page.
- Request records current booking and requested change details.
- Request has a pending status when submitted.
- Staff can review related booking information.
- Request status can be updated later.


## US20 - Tests and Documentation Traceability

As a developer,  
I want tests and documentation to be linked to user stories and pull requests,  
So that project quality work is easy to verify.

### Acceptance Criteria

- Route and flow tests cover main user and staff journeys.
- Documentation explains how tests are organised.
- Pull requests are labelled with related user story labels.
- A traceability table links user stories to PR labels or PR numbers.
- CI quality checks are documented.