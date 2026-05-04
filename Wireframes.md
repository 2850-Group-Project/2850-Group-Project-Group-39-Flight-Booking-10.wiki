## First Frontend Wireframe Iteration

- Wireframes drawn by Dima
- First iteration for frontend

<img alt="728de9c8-1" src="https://github.com/user-attachments/assets/595b26ef-4c70-4c68-8589-ac45a7a7b8b7" />

## First Iteration - Home/Landing Page Focus

#### Landing Page

<img alt="33912cf9-1" src="https://github.com/user-attachments/assets/5681ab1a-ef6e-4958-a87e-57b287e03367" />

- Removed login/register button (user can only make a booking if they are registered, so, they should only be able to see the landing page if they are logged in already)
- Added return date which should dynamically appear based on toggle
- Passenger "button" should be a drop down that allows the user to added multiple adults/children/etc for that specific flight booking

- When clicking search, DB should return flights within 10 days either side of of the departure/return dates
- DB search query should take into account the dates, as well as the start and end destinations

#### Landing Page - Routes

**GET "/flights/search"**: User inputs data on the landing page form, the data is sent as a GET request to the flights/search route, which returns the list of flights based on that data. The flights/search page is then rendered using the returned data

**GET "/profile"**: If user is logged in (user_session data) load profile data, otherwise redirect to login page

**GET "/profile/bookings"**: If user is logged in (user_session data) load profile data, otherwise redirect to login page 


## First Iteration – Login/User Login Page Focus

#### User Login Page

<img alt="User login page fixed wireframe" src="https://github.com/user-attachments/assets/afab93eb-18a3-439f-9187-530a7a975396" />

- Based on the initial wireframe (single combined login concept), I split authentication into four dedicated pages: **User Login**, **User Register**, **Staff Login**, and **Staff Register**. This reduces UI complexity and avoids mixing user/staff flows on one screen.
- The **User Login** page follows the SkyFlow visual style (two-column layout with a left “hero” section + right login card).
- The social buttons (Google/Apple) are present for UI completeness, but the real authentication path is **email + password**.
- Navigation links are included to support the intended user journeys:
  - “Create Account” links to **/register**
  - “Login as staff” links to **/staff/login**
- Error handling is supported: when credentials are invalid, the page re-renders with an **error message** shown inside the login card (via Pebble `{% if error %}`).

#### User Login – Routes

**GET "/login"**: Renders `login.peb` (User Login UI). If an error exists, it is displayed in the template.

**POST "/login"**: Reads email/password from the form, validates against the database using `AuthService.login(email, password)`. If valid, it loads the user record using `UserTableAccess().findByEmail(email)`, stores session data in `UserSession`, then redirects to **/home**. If invalid, it re-renders `login.peb` with `"Invalid credentials"`.

## First Iteration - Login/User Registration Page Focus

#### User Registration Page (Create Account)

<img alt="user-register-fixed_wireframe" src="https://github.com/user-attachments/assets/3e824ece-77e4-4a45-b858-4b1aa997586c" />

- Split the original combined wireframe login page into separate pages for clearer flows: user login, user register, staff login, and staff register.
- Added a persistent top-right “Log In” button so users can return to the login page at any time without needing browser back navigation.
- Registration form collects first name, last name, email, and password. First/last name are optional UI fields, while email/password are required for account creation.
- Included “Google/Apple” buttons as placeholder UI elements (non-functional) to match the intended design language.
- Added basic UX indicators (e.g., “STRONG PASSWORD” label) and agreement checkboxes; Terms/Privacy links are placeholders.
- Successful registration redirects users to the login page, while duplicate accounts trigger an error message rendered in the same page.

#### User Registration Page - Routes

**GET "/register"**: Renders the user registration page (`register.peb`). This is the entry point for new users creating an account.

**POST "/register"**: Receives form parameters (`email`, `password`, `firstName`, `lastName`) and calls `AuthService.register(...)`.  
- If registration succeeds, redirects to **"/login"**.  
- If the user already exists, re-renders `register.peb` with an `error` message.

**GET "/login"**: Provides a direct navigation target for the topbar “Log In” button and for post-registration redirect.

## First Iteration - Login/Staff Login Page Focus

#### Staff Login Page

<img alt="staff-login-fixed_wireframe" src="https://github.com/user-attachments/assets/7e9c2f2b-1fa0-4022-ae9d-2d3804e352cb" />

- Split the original combined wireframe authentication idea into dedicated pages, including a separate **Staff Login** screen to avoid mixing staff/admin access with user access.
- Built a staff-specific hero panel (“Staff Portal”) to communicate that this is a restricted operational interface (flights, bookings, support requests).
- Added a **“Back To User Login”** link inside the login card so staff can quickly switch back to the normal user login flow.
- Implemented a staff sign-in form that posts to `/staff/login` using **email + password**.
- Included “SSO” and “Security Key” buttons as placeholder UI elements (non-functional) to match the intended design language.
- On failed login, the same page is re-rendered with an `error` message to provide immediate feedback without leaving the page.
- On successful login, a staff session is created and the user is redirected to the staff dashboard.

#### Staff Login Page - Routes

**GET "/staff/login"**: Renders the staff login page (`staff_login.peb`).

**POST "/staff/login"**: Receives staff credentials (`email`, `password`) and validates them through `StaffAuthService.login(email, password)`.  
- If valid, sets `StaffSession(staffEmail = email)` and redirects to **"/staff/dashboard"**.  
- If invalid, re-renders `staff_login.peb` with `error = "Invalid staff credentials"`.

## First Iteration - Login/Staff Registration Focus

#### Staff Registration Page

<img alt="staff-register-fixed_wireframe" src="https://github.com/user-attachments/assets/a71e7f21-dfc2-40bb-86bf-7f6c9932293c" />

- Implemented a dedicated **Staff Registration** page to support onboarding for staff accounts without mixing staff and user registration flows.
- Added clear onboarding messaging (“Staff Onboarding”) and highlighted the two key inputs expected for staff accounts:
  - **Profile** details (first/last name)
  - **Role** field to support future access control (e.g., `admin`, `customer_service`)
- Built a registration form that posts to `/staff/register` and writes staff data into the database via `StaffAuthService.register(...)`.
- Added error feedback handling: if registration fails (e.g., staff already exists), the page is re-rendered with an `error` message.
- Included a **“Back to Login”** link so staff can return to `/staff/login` immediately after registration.

#### Staff Registration Page - Routes

**GET "/staff/register"**: Renders the staff registration page (`staff_register.peb`).

**POST "/staff/register"**: Receives staff registration fields (`firstName`, `lastName`, `email`, `password`, `role`) and calls `StaffAuthService.register(email, password, firstName, lastName, role)`.  
- If successful, redirects to **"/staff/login"**.  
- If unsuccessful, re-renders `staff_register.peb` with `error = "Staff already exists"`.

## First Iteration - S1-Dashboard/Staff Dashboard Page Focus

#### Staff Dashboard

<img alt="staff-dashboard-fixed_wireframe" src="https://github.com/user-attachments/assets/6f4c44c2-5f94-4cb1-8cf4-5149ef8e03e7" />

- Built a dedicated **Staff Dashboard** as the entry point after successful staff authentication.
- Implemented a full staff-portal layout with:
  - **Left sidebar navigation** (Operations Control, Flight Scheduler, Bookings, etc.)
  - **Top bar quick actions** (Flight Scheduler / Bookings / Logout) and staff profile display (name + role).
- Dashboard content is **database-driven** (no hardcoded business data):
  - **Active Flights** KPI: counts flights where status is not `cancelled`.
  - **Departures Today** KPI: counts flights whose `scheduledDepartureTime` matches today’s date prefix.
  - **System Alerts** KPI: counts open complaints (ComplaintTable status = `open`).
  - **Load Factor**: computed from seat availability (based on SeatTable totals vs non-available seats).
- Added an “Active Flight Operations” section that lists recent flights from the database:
  - Shows flight number/id fallback, destination IATA, departure time extraction, status, and capacity.
  - Explicitly avoids non-existent schema fields (e.g., gate/crew), keeping the UI aligned with current DB structure.
- Route access is protected using `StaffSession`:
  - If the staff is not logged in, redirect to `/staff/login`.
  - Uses the staff email in session to fetch staff name/role from `StaffTable`.

#### Staff Dashboard - Routes

**GET "/staff/dashboard"**:  
- Checks `StaffSession`; if missing, redirects to **"/staff/login"**.  
- Loads staff record from `StaffTable` by `session.staffEmail` to derive `staffName` and `staffRole`.  
- Queries live operational metrics from `FlightTable`, `SeatTable`, and `ComplaintTable`.  
- Builds a `model` map containing:
  - `staffEmail`, `staffName`, `staffRole`
  - `activeFlights`, `departuresToday`, `systemAlerts`
  - `flights` (recent flight list)
- Renders **"staff_dashboard.peb"** with the computed model.

## First Iteration - S2-Flights/Staff Flights Page Focus

#### Staff Flights

<img alt="staff-flights-fixed_wireframe" src="https://github.com/user-attachments/assets/8836ba5d-9cbf-4860-b50a-5864f3368188" />

- Implemented a staff-facing **Flight Scheduler** page to manage flight records directly from the database.
- Page layout is split into two functional panels:
  - **Left panel (Create / Edit Flight)**: a form that switches mode depending on whether an `edit` query parameter is present.
  - **Right panel (Flights List + Search)**: displays existing flights and provides quick actions (Edit / Delete).
- Added a top navigation bar with consistent staff portal links:
  - **Dashboard** → `/staff/dashboard`
  - **Logout** → `/staff/logout`
- Added flight search by **flight number**:
  - Search box submits `GET /staff/flights?q=...`
  - Filtering happens server-side (Exposed query), returning only matching flights.
  - “Clear” resets the query by linking back to `/staff/flights`.

#### Staff Flights - Database Behaviours

- **Create Flight** inserts a new row into `FlightTable`:
  - `flightNumber`, `originAirport`, `destinationAirport`, `scheduledDepartureTime`, `scheduledArrivalTime`, `status`, `capacity`
- Automatically generates seat records for new flights:
  - After inserting a flight, `createSeatsForFlight(newFlightId, capacity)` bulk-inserts seats into `SeatTable`
  - Seat codes are generated sequentially (e.g., `1A…1F`, `2A…2F`, etc.) up to `capacity` (defaulting to 180 if not provided)
- **Update Flight** updates `FlightTable` by flight id:
  - Also calls `createSeatsForFlight(id, capacity)` (but it will not duplicate seats because it exits if seats already exist)
- **Delete Flight** deletes the flight row by id (note: if foreign keys exist, deletion may require cascading or manual cleanup depending on DB constraints)

#### Staff Flights - Routes

**GET "/staff/flights"**:  
- Requires `StaffSession`; if missing, redirects to **"/staff/login"**.  
- Reads optional query params:
  - `edit` → sets edit mode and populates `editFlight`
  - `q` → filters flights by flight number (partial match)  
- Loads:
  - `airports` list from `AirportTable` for dropdowns
  - `flights` list from `FlightTable` joined with `AirportTable` aliases for IATA route display  
- Renders **"staff_flights.peb"** with:
  - `airports`, `flights`, `q`, `editId`, `editFlight`, plus `error`/`ok` messages

**POST "/staff/flights/create"**:  
- Validates origin/destination selection and prevents origin = destination.  
- Inserts new flight into `FlightTable`.  
- Determines `newFlightId`, then calls `createSeatsForFlight(newFlightId, capacity)`.  
- Redirects back to **"/staff/flights?ok=Flight created"**.

**POST "/staff/flights/update"**:  
- Validates id and route fields, updates flight row by id.  
- Calls `createSeatsForFlight(id, capacity)` (no-op if seats already exist).  
- Redirects back to **"/staff/flights?ok=Flight updated"**.

**POST "/staff/flights/delete"**:  
- Deletes the flight row by id.  
- Redirects back to **"/staff/flights?ok=Flight deleted"**.

**GET "/staff/logout"**:  
- Clears `StaffSession` and redirects to **"/staff/login"**.

## First Iteration - S3-/Staff Bookings Page Focus

#### Staff Bookings

<img alt="staff-bookings-fixed_wirefram" src="https://github.com/user-attachments/assets/e9874fba-445d-4387-972e-c99e40f798bf" />

- Implemented a staff-facing **Bookings** management page to create and maintain booking records in the database.
- The page is split into two main sections:
  - **Create Booking (top card)**: staff can create a booking with passenger details, select a flight, and set booking status.
  - **Existing Bookings (bottom card)**: staff can update an existing booking’s status, flight, and seat assignment.
- Added consistent top navigation with staff identity pill plus styled navigation buttons:
  - **Dashboard** → `/staff/dashboard`
  - **Logout** → `/staff/logout`
- Added **search by Booking ID**:
  - Search form submits `GET /staff/bookings?q=<bookingId>`
  - Results are filtered server-side using the booking table primary key.

#### Staff Bookings - Database Behaviours

- **Create Booking** inserts a new record set across related tables:
  - `BookingTable`: creates a new booking reference (`BK-...`), `createdAt`, `bookingStatus`, plus defaults (`paymentId=null`, `userId=null`, etc.)
  - `PassengerTable`: creates a passenger row linked to the new booking (`bookingId`)
  - `BookingSegmentTable`: creates a segment linking booking → flight (`flightId`)
  - `SeatAssignmentTable`: creates a seat assignment record linked to passenger + booking segment (seat starts as `null`)
- Optional seat assignment on create:
  - If a seat is selected, the backend validates:
    - the seat exists
    - the seat belongs to the selected flight
    - the seat status is `"available"`
  - If valid, it updates:
    - `SeatTable.status` → `"occupied"`
    - `SeatAssignmentTable.seatId` → selected seat id

- **Update Booking** supports three dimensions of updates:
  1. **Status update**: updates `BookingTable.bookingStatus`
  2. **Flight update** (via `BookingSegmentTable.flightId`):
     - If flight changes, the system clears seat assignment:
       - old seat (if any) is set back to `"available"`
       - seat assignment is set to `null`
  3. **Seat update** (only if flight did not change):
     - If seat cleared: old seat becomes `"available"`, assignment becomes `null`
     - If seat selected: checks seat belongs to the current flight, then:
       - old seat becomes `"available"` (if different)
       - new seat becomes `"occupied"`
       - assignment updates to new seat id

#### Staff Bookings - Routes

**GET "/staff/bookings"**:  
- Requires `StaffSession`; if missing, redirects to **"/staff/login"**.  
- Reads optional query param:
  - `q` → booking id filter  
- Loads:
  - staff details from `StaffTable` for header display (`staffName`, `staffRole`)
  - flights list from `FlightTable` (joined with `AirportTable` aliases) to populate flight dropdowns
  - `seatsByFlight` map from `SeatTable` to populate the seat dropdown (filtered per booking’s current flight)
  - bookings list from joined tables:
    - `BookingTable`, `PassengerTable`, `BookingSegmentTable`, `SeatAssignmentTable`, `SeatTable`
  - bookings are filtered by `BookingTable.id` when `q` is present  
- Renders **"staff_bookings.peb"** with:
  - `staffName`, `staffRole`, `flights`, `q`, `seatsByFlight`, `bookings`

**POST "/staff/bookings/create"**:  
- Validates required fields: `passengerEmail`, `flightId`, `bookingStatus`.  
- Inserts into booking + passenger + segment + seat assignment tables inside a transaction.  
- Optionally assigns a seat if valid for that flight.  
- Redirects back to **"/staff/bookings"**.

**POST "/staff/bookings/update"**:  
- Updates booking status if provided.  
- Updates booking’s flight via `BookingSegmentTable` and resets seat if flight changed.  
- Updates seat assignment only when seat belongs to the selected flight.  
- Redirects back to **"/staff/bookings"**.

## Second Iteration - Security Fix (Staff Registration Invite Code)

#### Change Summary

<img alt= " staff-register-second_fixed_wireframe " src= " https://github.com/user-attachments/assets/256c0bc0-dee5-4a31-b8e5-9af2a08f70d6" />

- Addressed a **security flaw** where anyone could access `/staff/register` and create a staff account.
- Added an **invite code validation step** in the backend so only users with the correct code can create staff accounts.
- If the invite code is incorrect, the registration page is re-rendered with an `error` message and the account is not created.
- This solution is intentionally lightweight (no DB schema changes) to quickly mitigate the risk while keeping implementation simple.

#### Staff Registration Page - Routes (Updated)

**POST "/staff/register"**: Now validates an additional field: `inviteCode`.

- Reads `inviteCode` from POST form parameters.
- Compares it against a backend constant (e.g., `expectedInvite = "STAFF-CHECK"`).
- If invalid:
  - re-renders `staff_register.peb` with `error = "Invalid invite code"`
  - stops execution early (`return@post`)
- If valid:
  - continues to call `StaffAuthService.register(email, password, firstName, lastName, role)` as before.

> Note: Invite codes are case-sensitive unless the backend normalises them (e.g., `uppercase()`).

## First Iteration - User Dashboard/My Profile PageFocus

#### My Profile Page (My Account)

<img alt="my-profile-page-fixed_wireframe" src="https://github.com/user-attachments/assets/b0f7e690-062f-41e3-8fdf-6ad88a485ca8" />

- Implemented a dedicated **My Profile / My Account** page to separate account management from the flight search landing page.
- Page is **session-protected**: users must be logged in (valid `UserSession`) to access the profile. Unauthenticated access redirects to **/login**.
- Displays key account details using session + database-backed user data (e.g., first name shown in the UI, email as the account identifier).
- **My Bookings** button links to `/profile/bookings`
- **Logout** button links to `/logout`
- Designed as a foundation for future iterations (e.g., editing personal details, updating password, loyalty/profile settings), while keeping current scope aligned with Sprint 1.

#### My Profile – Routes

**GET "/profile"**: If `UserSession` exists, renders `my_profile.peb` with session/user data. If no session exists, redirects to **/login**.

**GET "/profile/bookings"**: Intended navigation target from the profile topbar. If user is logged in, renders the bookings page; otherwise redirects to **/login**. (Implemented separately in the bookings/profile routes file.)

**GET "/logout"**: Clears the `UserSession` cookie and redirects to **/** (or **/login**, depending on the current routing design).


## First Iteration - User Profile / My Bookings Page Focus

#### My Bookings Page

<img alt="my-bookings-fixed_wireframe" src="https://github.com/user-attachments/assets/2d46b5e0-9084-46d0-8b8d-8ec9c0cf2bd4" />

- Implemented a dedicated **My Bookings** page where users can view booking history pulled directly from the database (no hard-coded data).
- Displays booking-level information (e.g., booking reference, booking id, created date/time, status).
- Displays segment-level information under each booking (flight number, route using airport codes/names, scheduled departure/arrival, and seat code when assigned).
- Added filtering controls to help users locate bookings more efficiently:
  - Booking search uses **Booking ID** because it is the most precise identifier (more reliable than searching passenger/user strings).
  - Status filter allows quick filtering by booking state (e.g., confirmed vs cancelled).
- Added a working **Cancel** flow so the user can cancel an eligible booking and immediately see the status updated on the page.

#### My Bookings – Routes

**GET "/profile/bookings"**: Renders `my_bookings.peb` (My Bookings UI).  
- Requires `UserSession`. If session is missing, redirects to **/login**.  
- Loads the logged-in user record from `UserTable` using the email stored in session. If the user cannot be resolved, redirects to **/404**.  
- Queries the database to fetch the user’s bookings from `BookingTable` (filtered by `BookingTable.userId`).  
- Joins booking segments and flight/airport tables (via `BookingSegmentTable`, `FlightTable`, `AirportTable`) to display route and flight details, and joins seat tables (via `SeatAssignmentTable`, `SeatTable`) to display seat information when available.  
- Supports optional query parameters for filtering:
  - `q` (optional): filters by **booking id** (numeric)
  - `status` (optional): filters by **booking status** (e.g., `pending`, `confirmed`, `cancelled`)
- Groups rows by booking so each booking can display multiple segments in the UI.

**POST "/profile/bookings/cancel"**: Cancels a booking owned by the logged-in user.  
- Requires `UserSession`. If session is missing, redirects to **/login**.  
- Reads `bookingId` from the form, verifies the booking belongs to the current user (`BookingTable.userId` match).  
- Updates `BookingTable.bookingStatus` to `cancelled` and sets `cancelledAt` if your schema supports it.  
- Redirects back to **/profile/bookings** after updating.

**GET "/404"**: Renders `404.peb` with HTTP 404 status for unimplemented/invalid pages.


## Second Iteration - Password Confirmation (User Registration)

#### User Registration Page (Create Account)

<img alt="User registration page second iteration fixed wireframe" src="https://github.com/user-attachments/assets/008e21a7-42d0-48bd-9cd6-cec779b01782" />

- Added a **“Confirm Password”** field so users must enter their new password twice to reduce signup errors.
- Registration now **fails with an inline error** if `password` and `confirmPassword` do not match, and no user record is created.

#### User Registration Page - Routes

**POST "/register"**: Receives form parameters (`email`, `password`, `confirmPassword`, `firstName`, `lastName`) and validates that `password == confirmPassword` before calling `AuthService.register(...)`.  
- If passwords do not match, re-renders `register.peb` with an `error` message.  
- If passwords match, continues with existing registration flow (success → redirect to **"/login"**, failure → show `"User already exists"`).


## Third Iteration - Password Confirmation (Staff Registration)

#### Staff Registration Page

<img alt="Staff registration page third iteration fixed wireframe" src="https://github.com/user-attachments/assets/09a3216f-8566-41eb-bb7b-3e1bebaec5d6" />

- Added a **“Confirm Password”** field so staff must enter their new password twice.
- Staff registration now **fails with an inline error** if `password` and `confirmPassword` do not match, before any staff account creation happens.

#### Staff Registration Page - Routes

**POST "/staff/register"**: Receives form parameters (`firstName`, `lastName`, `email`, `password`, `confirmPassword`, `inviteCode`, `role`) and validates that `password == confirmPassword` before invite-code validation and `StaffAuthService.register(...)`.  
- If passwords do not match, re-renders `staff_register.peb` with an `error` message.  
- If invite code is invalid, re-renders `staff_register.peb` with an `error` message.  
- If both checks pass, continues with existing registration flow (success → redirect to **"/staff/login"**, failure → show `"Staff already exists"`).

## First Iteration - User Change Request / Staff Notifications Focus

#### User Change Request Page

<img alt="user-change-request-fixed_wireframe" src="https://github.com/user-attachments/assets/a017d21d-3ef7-4509-a1a5-182ea080522c" />

- Implemented a dedicated **Change Request** page that users access from the **My Bookings** “Change” action (instead of directly editing bookings in-place).
- Submits change requests into a new `change_request` table so requests can be reviewed/processed by staff before any booking/segment changes are applied.
- Captures request-level details including:
  - `requestId` (unique request identifier)
  - booking + segment references (which booking/segment is being changed)
  - requested changes (new flight and/or new seat)
  - request status (e.g., pending / approved / rejected / cancelled)
- Added flight re-selection support by allowing users to **search by flight number** and pick a new flight option from the results.
- Added a small topbar navigation button to return directly back to **My Bookings**.

#### User Change Request – Routes

**GET "/profile/change-request"**: Renders the user change request page (Change Request UI).  
- Requires `UserSession`. If session is missing, redirects to **/login**.  
- Loads the target booking/segment context so the user knows what they are requesting to change.  
- Loads available flight options and supports search by flight number (query param-based filtering) to reduce scrolling.

**POST "/profile/change-request"**: Creates a new change request record for the logged-in user.  
- Requires `UserSession`. If session is missing, redirects to **/login**.  
- Validates the booking/segment belongs to the logged-in user before inserting a request.  
- Inserts a row into `change_request` containing the current flight reference and the requested flight/seat values, with initial `status = "pending"`.  
- Redirects back to **/profile/bookings** (or returns to the change request page with an error if validation fails).



#### Staff Notifications Page (Change Requests)

<img alt="staff-notifications-fixed_wireframe" src="https://github.com/user-attachments/assets/9914f251-3a0c-4334-b6e0-5d32f847bf1d" />

- Implemented a staff-side **Notifications** page to manage user-submitted change requests.
- Displays a list of requests from the `change_request` table including request id, related booking/segment, requested flight/seat, timestamps, and current status.
- Added a **Request ID search** to quickly locate a specific request (more precise than free-text searching).
- Added staff controls:
  - **Complete** action: updates request status to `complete` (so requests can be marked processed without deleting).
  - **Delete** action: removes the request record (separate from complete so “complete-but-not-deleted” remains possible).

#### Staff Notifications – Routes

**GET "/staff/notifications"**: Renders the staff notifications page (Change Request management UI).  
- Requires `StaffSession`. If session is missing, redirects to **/staff/login**.  
- Queries `change_request` to list requests (ordered newest-first).  
- Supports optional query param:
  - `q` (optional): filters by **request id** (numeric)

**POST "/staff/notifications/update"**: Updates the status of a change request.  
- Requires `StaffSession`. If session is missing, redirects to **/staff/login**.  
- Reads `requestId` and `status` from the form.  
- Updates `change_request.status` (e.g., sets to `complete`) and updates `updated_at`.  
- Redirects back to **/staff/notifications**.

**POST "/staff/notifications/delete"**: Deletes a change request.  
- Requires `StaffSession`. If session is missing, redirects to **/staff/login**.  
- Reads `requestId` from the form and deletes the matching request row.  
- Redirects back to **/staff/notifications**.

## First Iteration – Seat Selection Page Focus (New Page Added)

#### Seat Selection Page

<img alt="seat-selection-fixed_wireframe" src="https://github.com/user-attachments/assets/07feae7f-a2fd-4b58-9a1a-5a36cb046dc2" />

- Added a new **Seat Selection** page (`seat_selection.peb`) which was **not included in the original wireframe**.  
- In the original wireframe, the booking flow included a **Flight Details / Fare Class Selection** page between search results and passenger details.  
  - Original flow: **Search Results → Flight Details / Fare Class Selection → Passenger Details → Payment**
- Our current implementation flow differs due to how the booking session is handled:
  - Current flow: **Search Results → Passenger Details → Seat Selection → Payment**
- The page renders an **interactive seat map** (clickable seat buttons) instead of a simple dropdown/table selection UI.
- Seat map layout is generated using **flight capacity tiers** (3 aircraft categories):
  - **Narrow-body** (≤ 180 seats): 6 seats per row (ABC | DEF)
  - **Wide-body** (≤ 350 seats): 8 seats per row (AB | CDEF | GH)
  - **Jumbo-jet** (> 350 seats): 10 seats per row (ABC | DEFG | HJK)
- If seat records exist in the database for the selected flight, the UI marks seats as **available/occupied** using `seat.status`.  
  If not, the seat map still renders based on capacity and defaults seats to **available** (so the UX remains usable).
- The top bar includes navigation back to **My Bookings** and supports the same SkyFlow UI style (dark cards, pills, badge-style metadata, consistent buttons).
- Seat selection is designed to be **one-click submit**: clicking a seat immediately posts the form (no extra confirmation button required).

#### Seat Selection – Routes

**GET "/flights/seats"**: Renders `seat_selection.peb` (Seat Selection UI).  
- Requires `UserSession` and `BookingSession`. If missing, redirects to **/login** or **/home**.  
- Reads the selected outbound flight from `BookingSession.outboundFlightId`. If missing, redirects to **/flights/search**.  
- Loads flight + route labels using `FlightTableAccess` and `AirportTableAccess`.  
- Generates the seat map using the flight `capacity` (3 aircraft tiers), and overlays DB seat status if seat rows exist for that flight.  
- Supports optional query params:
  - `selected`: highlights a previously-selected seat in the UI
  - `error`: shows an error message banner
  - `ok`: shows a success message banner

**POST "/flights/seats"**: Submits a seat choice from the seat map.  
- Requires `UserSession` and `BookingSession` (ensures booking flow state exists).  
- Reads `seatCode` from the submitted form.  
- If DB seats exist for the flight, validates:
  - the seat code exists for that flight
  - the seat is still `available`
- Redirects forward to **"/flights/payment"** carrying the chosen `seatCode` as a query param (or equivalent handoff mechanism in the current flow).

## First Iteration - Flight Search Results Page Focus

#### Flight Search Results Page

- Implemented a dedicated **Choose Your Flight** results page after the user submits the landing page search form.
- The page shows a search summary at the top, including origin/destination, trip type, travel dates, and passenger count.
- Results are split into carousel-style sections:
  - **Outbound flights**
  - **Return flights** only when `tripType == "return"`
- Each flight card displays departure/arrival time, airport codes, duration, flight number, status, and cheapest fare price.
- Selecting a flight posts to `/flights/select`, highlights the selected card, and reveals the continue button only when the required leg(s) have been selected.

#### Flight Search Results - Routes

**GET "/flights/search"**: Requires `UserSession`, reads search query params, queries flights around the selected date(s), and renders `flight_search.peb`.

**POST "/flights/select"**: Receives `flightId`, `fareId`, and `leg`, then stores the selected outbound/return flight in `BookingSession`.

**GET "/airports/search"**: Returns airport suggestions as JSON for the landing page autocomplete.


## First Iteration - Passenger Details Page Focus

#### Passenger Details Page

- Added a dedicated **Passenger Details** page between flight selection and seat selection.
- Passenger forms are generated dynamically from `BookingSession.search` counts for adults, children, and infants.
- Each passenger is shown in a separate card with fields for identity and travel document details.
- Submitting the form saves passenger rows linked to the current booking id.

#### Passenger Details - Routes

**GET "/flights/passengers"**: Requires `UserSession` and a booking session with search data, builds passenger form models, and renders `flight_passengers.peb`.

**POST "/flights/passengers/submit"**: Reads indexed passenger form fields, inserts records into `PassengerTable`, and redirects to **"/flights/seats"**.


## First Iteration - Payment Page Focus

#### Payment Page

- Implemented a dedicated **Payment Details** page after seat selection.
- Displays the booking summary and calculated total price.
- Collects card number, expiry, and CVV.
- Keeps booking-flow navigation links such as Back to passengers, My Bookings, and My Account.

#### Payment - Routes

**GET "/payment"**: Requires `UserSession` and `BookingSession`, calculates booking total and point redemption data, then renders `payment.peb`.

**POST "/payment"**: Creates a payment record, updates booking session total, creates/updates the booking, awards loyalty points, and redirects to **"/confirmation"**.


## Second Iteration - Loyalty Points Redemption (Payment Page)

#### Payment Page Update

- Added a **Redeem Points** section to the payment page.
- Displays user point balance and maximum available discount.
- Added a toggle button that updates the hidden `pointsToRedeem` input and recalculates the displayed total.
- Backend applies the points discount during payment submission.

#### Payment Routes - Updated

**GET "/payment"**: Now loads `pointsAvailable` and `maxDiscount`.

**POST "/payment"**: Now supports `pointsToRedeem` and subtracts the redeemed discount from the final paid amount.


## First Iteration - Booking Confirmation Page Focus

#### Confirmation Page

- Implemented a dedicated **Booking Confirmed** page after successful payment.
- Displays booking id, trip type, passenger count, outbound flight details, fare id, and final ticket price.
- If the booking has a return leg, return flight details are displayed conditionally.
- Displays loyalty points earned.
- Provides navigation to **View Booking** and **Back to home**.

#### Confirmation - Routes

**GET "/confirmation"**: Requires `UserSession` and `BookingSession`, calculates points earned, and renders `confirmation.peb`.


## First Iteration - Complaints / Support Page Focus

#### Complaint Submission Page

- Implemented a customer-facing **Submit a Complaint** page.
- Form includes complaint category, message textarea, and live character counter.
- Supports success and error flash messages through query parameters.
- Page is protected so only logged-in users can submit complaints.

#### Complaint Submission - Routes

**GET "/complaints"**: Requires `UserSession` and renders `complaints.peb`.

**POST "/complaints/submit"**: Reads `type` and `message`, validates the message, resolves the current user, inserts a complaint row, and redirects with success/error query params.


## First Iteration - Profile Complaints Page Focus

#### My Complaints Page

- Added a dedicated **My Complaints** page for tracking submitted support complaints.
- Lists complaint id, type, status, created timestamp, and message body.
- Shows an empty state when the user has not submitted complaints.
- Includes a **New Complaint** button linking back to `/complaints`.

#### My Complaints - Routes

**GET "/profile/complaints"**: Requires `UserSession`, loads complaints for the current user, and renders `profile_complaints.peb`.


## First Iteration - 404 / Not Found Page Focus

#### 404 Page

- Implemented a shared **404 Not Found** page.
- Keeps the standard SkyFlow navigation and footer.
- Provides quick actions to return home or view bookings.
- Used by direct `/404` access and invalid/unavailable page redirects.

#### 404 - Routes

**GET "/404"**: Renders `404.peb` with HTTP 404 status.

**Unknown routes**: Should render the shared 404 template with HTTP 404 status.

**GET "/profile/notifications"**: Placeholder route that redirects to **"/404"**.


## Second Iteration - Seat Selection Multi-Passenger Assignment Update

#### Seat Selection Page Update

- Updated seat selection from a single-seat flow into a **multi-passenger seat assignment** flow.
- Loads passengers linked to the current booking and assigns seats in sequence.
- Added passenger list, seat legend, status bar, selected seat summary, and reset button.
- Continue button is disabled until every passenger has a selected seat.
- Seat selections are stored as `{ passengerId: seatCode }` and submitted through hidden input `selectedSeats`.
- Seat buttons now expose the actual seat code to screen readers using `aria-label="{{ s.code }}"`.

#### Seat Selection Routes - Updated

**GET "/flights/seats"**: Loads passengers, selected flight, and generated seat map, then renders `seat_selection.peb`.

**POST "/flights/seats"**: Parses `selectedSeats`, validates selected seats, creates booking segment/seat assignments, and redirects to **"/payment?ok=Seats assigned successfully"**.


## Second Iteration - My Bookings Cancel/Delete Behaviour Update

#### My Bookings Page Update

- Updated **My Bookings** with different actions based on booking status.
- Active bookings can be cancelled through a confirmation modal.
- Cancelled bookings can be deleted through a separate confirmation modal.
- Destructive actions now require explicit confirmation.
- Repeated action buttons include contextual screen-reader labels using booking references.

#### My Bookings Routes - Updated

**POST "/profile/bookings/cancel"**: Verifies ownership, frees assigned seats, deletes seat assignments, marks the booking as cancelled, and redirects to **"/profile/bookings"**.

**POST "/profile/bookings/delete"**: Verifies ownership, deletes related seat assignments/segments, deletes the booking, and redirects to **"/profile/bookings"**.


## Second Iteration - Change Request Routes Update

#### User Change Request Page Update

- Updated the change request flow to use `/profile/bookings/change`.
- The page loads current booking context including route, flight, segment, seat, departure, and arrival details.
- Users can search for a requested flight by flight number.
- Selecting a flight refreshes available requested seats for that flight.
- Requests are inserted into `ChangeRequestTable` instead of directly modifying the booking.

#### User Change Request Routes - Updated

**GET "/profile/bookings/change"**: Requires `UserSession` and `bookingId`, verifies ownership, loads current booking context, searches flights if `flightQ` is present, and renders `change_request.peb`.

**POST "/profile/bookings/change"**: Reads requested flight/seat/reason, validates ownership and seat-flight match, inserts a change request, and redirects back to bookings with a success or error message.


## Second Iteration - Staff Notifications Status Route Update

#### Staff Notifications Page Update

- Updated staff notifications to use a status dropdown rather than a single complete action.
- Staff can set request status to pending, approved, rejected, cancelled, or complete.
- Request rows include user, booking, segment, current flight, requested flight, requested seat, reason, and timestamps.
- Delete remains separate from status update.

#### Staff Notifications Routes - Updated

**GET "/staff/notifications"**: Requires `StaffSession`, loads staff details and change requests, supports request-id search with `q`, and renders `staff_notifications.peb`.

**POST "/staff/notifications/status"**: Updates a change request status and redirects back to notifications.

**POST "/staff/notifications/delete"**: Deletes a change request and redirects back to notifications.


## Second Iteration - Accessibility and Large Font Support

#### Accessibility Update

- Added shared **Large Font** toggle support across customer and staff pages.
- Font preference is stored in `localStorage` as `skyflow_large_font`.
- Toggle text switches between **Large Font** and **Normal Font**.
- Toggle state is exposed with `aria-pressed`.
- Added `aria-label` attributes to buttons across Pebble templates.
- Repeated actions include contextual labels such as booking reference, flight number, or request id.
- Seat selection buttons use the actual seat code as their screen-reader label.

#### Files Updated

- `Large_Font.js`
- shared page templates using `data-large-font-toggle`
- customer booking templates
- staff management templates
- `seat_selection.peb`


## Second Iteration - Screen Reader Accessibility / WAI-ARIA Compliance

#### All Pebble Pages Accessibility Update

- Added explicit accessible names for every visible interactive control across Pebble templates:
  - buttons
  - text inputs
  - date inputs
  - password inputs
  - checkboxes
  - selects
  - textareas
- Connected visible labels to controls using `for` / `id` where practical.
- Added `aria-label` / `aria-labelledby` where generated repeated controls need unique names.
- Added `role="alert"` for validation/error messages so screen readers announce failures immediately.
- Added `role="status"` and `aria-live="polite"` for non-error state updates.
- Marked placeholder/non-functional UI actions as disabled so screen reader users do not treat them as working actions.
- Removed negative `letter-spacing` values across frontend CSS to improve readability, especially when large-font mode is enabled.
- Improved the Large Font toggle so it behaves like an accessible toggle button with:
  - `role="button"`
  - `aria-pressed`
  - dynamic `aria-label`
  - keyboard support for Space

#### Home / Landing Page Accessibility Update

- Converted the passenger selector from a clickable `div` into a real `button`.
- Added `aria-haspopup`, `aria-expanded`, `aria-controls`, and `aria-labelledby` to the passenger dropdown trigger.
- Added live passenger count updates for adults, children, and infants.
- Added combobox/listbox semantics to the origin and destination autocomplete fields:
  - `role="combobox"`
  - `aria-autocomplete="list"`
  - `aria-expanded`
  - `aria-controls`
  - `aria-activedescendant`
  - dropdown options use `role="option"` and `aria-selected`
- Added `aria-pressed` to the trip type controls.
- Fixed the airport swap action so it swaps both visible input values and hidden submitted values.

#### Flight Search Accessibility Update

- Added list semantics to outbound and return flight carousels.
- Added accessible labels to each flight card describing flight number, route, departure time, and price.
- Added `aria-pressed` to flight selection buttons so selected flight state can be announced.
- Added live announcement support for the continue action becoming available.

#### Passenger Details Accessibility Update

- Added unique accessible names for generated adult, child, and infant passenger fields.
- Each repeated passenger input now identifies both passenger type and passenger number, e.g. “Adult 1 first name”.
- Travel document fields now expose unique labels for document type, document number, issuing country, and expiry date.

#### Seat Selection Page Accessibility Update

- Added a screen-reader-only instruction explaining how seat selection works.
- Added `role="group"` and `aria-describedby` to the seat map.
- Every seat button now has an accessible label containing the corresponding seat code, position, and status.
  - Example: `Seat 12A, window, available`
  - Selected seats update to: `Seat 12A, window, selected`
- Occupied seats remain disabled and expose their occupied state.
- Added `aria-pressed` to selectable seat buttons.
- Added keyboard support so seat buttons can be selected with Enter or Space.
- Added live updates for:
  - current passenger being assigned
  - selected seat count
  - selected seat list
  - continue button availability
- Continue button now updates `aria-disabled` when all passengers have assigned seats.

#### Payment Page Accessibility Update

- Connected card number, expiry, and CVV labels to their inputs.
- Added payment autocomplete hints for card fields.
- Added `aria-pressed` and dynamic `aria-label` to the Use Points button.
- Added live updates for total price and points discount changes.

#### My Bookings Accessibility Update

- Connected booking filter labels to status and booking ID controls.
- Added accessible empty-state status messaging.
- Updated cancel/delete confirmation popups to proper modal dialogs:
  - `role="dialog"`
  - `aria-modal="true"`
  - `aria-labelledby`
  - `aria-describedby`
  - focus moves into the modal when opened
  - focus returns to the triggering control when closed
  - Escape closes open modals
- Fixed the delete modal JavaScript selector bug.

#### Staff Pages Accessibility Update

- Added accessible names to staff booking, flight, notification, and search controls.
- Added `role="alert"` / `role="status"` to staff error and success messages.
- Added `aria-current="page"` to active staff navigation where applicable.
- Disabled placeholder staff navigation links that do not currently route to implemented pages.
- Added hidden labels for compact staff search inputs where visible layout space is limited.

#### Screen Reader Verification Notes

- Static accessibility check confirms every visible `input`, `select`, `textarea`, and `button` has an explicit accessible name.
- Seat selection has special handling so each seat button announces the corresponding seat code.
- Dynamic UI states now expose screen-reader-friendly announcements instead of relying only on visual changes.

## Second Iteration - App Side Bug Fixes From Test Failures

#### Change Summary

- Fixed unknown routes returning HTTP 200 instead of HTTP 404.
- Fixed complaint submission crashing when `createdAt` was missing.
- Fixed protected booking/passenger/seat/payment flows continuing execution after redirect.
- Fixed unauthenticated or missing-session booking routes so they stop immediately after redirect.
- Fixed payment route ordering so missing booking session redirects to `/home` as expected by tests.
- Fixed seat selection route behaviour when booking session or outbound flight data is missing.

#### Backend Route Behaviour Updates

**Unknown routes**: Now return `404 Not Found` with `404.peb` instead of rendering the 404 page with status 200.

**Protected user routes**: `AuthService.requireUser(call)` now returns `null` after redirecting to `/login`, so route handlers stop immediately and do not continue into protected logic.

**Protected booking routes**: `AuthService.requireBooking(call)` now returns `null` after redirecting to `/home`, so route handlers stop immediately when booking session state is missing.

**POST "/complaints/submit"**: Complaint creation now uses the complaint table access helper so required fields such as `createdAt` are populated consistently.

**GET/POST "/flights/seats"**:
- If the user is unauthenticated, redirects to `/login`.
- If booking session is missing, redirects to `/home`.
- If outbound flight is missing, redirects to `/flights/search`.
- Route execution stops after each redirect.

**GET/POST "/payment"**:
- Checks booking session first.
- If booking session is missing, redirects to `/home`.
- If user session is missing, redirects to `/login`.
- Route execution stops after each redirect.
