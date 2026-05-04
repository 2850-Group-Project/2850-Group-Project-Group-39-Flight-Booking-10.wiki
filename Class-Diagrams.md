# Flight Booking System — Class Diagram Document

 
## High-Level Architecture Overview
 
The system is organized into six architectural layers. Each layer has a distinct responsibility, and dependencies flow strictly downward (with the exception of session objects, which are shared laterally across the routing layer).
 
```

┌─────────────────────────────────────────────────────────────────┐
│                           ROUTING                               │
│  authRoutes   staffAuthRoutes   pagesRoutes   staffPagesRoutes  │
│  flightSelectRoutes   airportSearchRoutes   bookingRoutes       │
│  seatSelectionRoutes   paymentRoutes   confirmationRoutes       │
│  complaintsRoutes   changeRequestRoutes   staffBookingsRoutes   │
│  staffNotificationsRoutes                                       │────────┐
└────────────────────────┬────────────────────────────────────────┘        |
                         │ calls                                           |
┌────────────────────────V────────────────────────────┐                    |
│               SERVICES ABSTRACTIONS                 │                    | or calls
│   AuthService   StaffAuthService   PointsService    │                    |
│   AirportImportService   FlightImportService        │                    |
└────────────────────────┬────────────────────────────┘                    |
                         | calls                                           |
┌────────────────────────V────────────────────────────────────────────┐    |
│                          DATA ACCESS                                │<───┘
│   AirportTableAccess   FlightTableAccess   UserTableAccess          │
│   BookingTableAccess   PassengerTableAccess   SeatTableAccess       │
│   PaymentTableAccess   StaffTableAccess   ComplaintTableAccess      │
│   NotificationTableAccess   ChangeRequestTableAccess                │
│   BookingSegmentTableAccess   SeatAssignmentTableAccess             │
│   FareClassTableAccess   FlightFareTableAccess   PointsTableAccess  │
└────────────────────────┬────────────────────────────────────────────┘
                         │ queries via Exposed 
┌────────────────────────V────────────────────────────────────────┐
│                   DATABASE TABLES                               │
│   AirportTable   FlightTable   FareClassTable   FlightFareTable │
│   UserTable   BookingTable   PaymentTable   PassengerTable      │
│   BookingSegmentTable   SeatTable   SeatAssignmentTable         │
│   StaffTable   ComplaintTable   NotificationTable               │
│   ChangeRequestTable   UserPointsTable   PointsTransactionTable │
└────────────────────────┬────────────────────────────────────────┘
                         │ maps rows to
┌────────────────────────V────────────────────────────────────────┐
│                      DATABASE MODELS                            │
│   User   Airport   Flight   FlightFare   FareClass              │
│   Booking   BookingSegment   Passenger   Payment                │
│   Seat   SeatAssignment   Staff   Complaint   Notification      │
│   ChangeRequest   UserPoints   PointsTransaction                │
│   FlightWithFares   FareOption   PassengerInput   FlightSearch  │
│   UserSession   StaffSession   BookingSession                   │
└─────────────────────────────────────────────────────────────────┘
 
┌───────────────────────────────────────────────────────────────────┐
│                  EXTERNAL INTEGRATION                             │
│   AviationStackClient                                             │
│   ApiAirport   ApiFlight   AirportApiResponse   FlightApiResponse │
│   Pagination   ApiFlightEndpoint   ApiFlightInfo   ApiAircraft    │
└────────────────────────┬──────────────────────────────────────────┘
                         │ used by
                         V
     AirportImportService  FlightImportService
 
┌─────────────────────────────────────────────────────────────────┐
│                    GENERAL INFRASTRUCTURE                       │
│   ROUTING --> ACCESS LOGIC --> EXPOSED + MODELS --> DATABASE    │
└─────────────────────────────────────────────────────────────────┘

```
 
### How Layers Interact With Each Other
 
---
 
| From | To | Mechanism |
|---|---|---|
| Routes | Services | Direct function calls |
| Routes | Access classes | Direct function calls (or use service abstraction when available) |
| Services | Access classes | Direct function calls |
| Access classes | Tables | Exposed `transaction { }` blocks |
| Tables | Models | `ResultRow.to{Models}()` mapper functions |
| Routes | Session models | Ktor session cookies (`call.sessions.get/set`) |
| Import services | AviationStackClient | HTTP API calls |
| Application | DBFactory | `initialiseDatabase()` at startup |
| DBFactory | All Tables | `SchemaUtils.create(...)` |
 

 

## Individual Class Descriptions
 
---
 
### Infrastructure

#### `Application` (entry point for system)

The Ktor entry point for the system, responsible for initialising the routes and database connection.

| Function | Description |
|---|---|
| `main(args)` | Starts the Ktor server |
| `module()` | Calls configure, init DB, register routes |
| `testModule(testDbUrl)` | Test variant that accepts an override DB URL |
| `configureServer()` | Installs plugins: logging, status pages, JSON serialisation, Pebble templates, session cookies |
| `initialiseDatabase(url?)` | Delegates to `DBFactory.init()` and handles start-up failures |
| `registerRoutes()` | Mounts all routes |
 
**Depends on:** `DBFactory`, all route modules, `configureServer` plugins from the `gradlew.build`.


 
#### `DBFactory` (object)

Manages database connection and schema creation/checking.

| Member | Type | Description |
|---|---|---|
| `init(url?)` | function | Connects to SQLite and runs `SchemaUtils.create(...)` for all tables |
| default URL | constant | `jdbc:sqlite:data/flight_booking_DB.db` |
 
**Depends on:** All `*Table` objects.

 
#### `PasswordUtil` (object)

Thin wrapper over jBCrypt.

| Function | Description |
|---|---|
| `hash(password)` | Returns a BCrypt hash of the plaintext password passed |
| `verify(password, hash)` | Returns `true` if plaintext matches the stored hash |
 
**Depends on:** jBCrypt library.
 

 
### Routing Layer
 
---
 
Each route module is a Kotlin extension function on `Route`. They handle HTTP request parsing, session validation, and Pebble template rendering/JSON responses.

 
#### `authRoutes()`
 
Handles user authentication.
 
| Route | Method | Description |
|---|---|---|
| `/register` | GET/POST | Render registration form; process new user creation |
| `/login` | GET/POST | Render login form; validate details and create/set session |
| `/logout` | GET | Clear user session and redirect |
 
**Calls:** `AuthService.register()`, `AuthService.login()`

 
#### `staffAuthRoutes()`

Handles staff authentication.

| Route | Method | Description |
|---|---|---|
| `/staff/login` | GET/POST | Validate staff login details and create/set session |
| `/staff/logout` | GET | Clear staff session |
 
**Calls:** `StaffAuthService.login()`
 

 
#### `pagesRoutes()`
 
Serves user-facing informational and management pages.
 
| Page | Description |
|---|---|
| Home / flight search | Renders the home page with search form |
| My bookings | Displays all bookings for user |
| Profile | Display and manage user profile interactions |
| Cancellation | Booking cancellations |
 
**Calls:** `AuthService.requireUser()`, various access classes.

 
#### `staffPagesRoutes()`

Serves staff dashboard and flight management pages.

| Page | Description |
|---|---|
| Staff dashboard | Display recent/summary of activity |
| Flight management | Display and manage flights |
 
**Calls:** `StaffAuthService`, access classes.


#### `flightSelectRoutes()`

Handles flight selection after a search. Creates or updates the `BookingSession`.

**Calls/Uses:** `FlightTableAccess`, `BookingSession`.


#### `airportSearchRoutes()`
 
Autocomplete JSON endpoint for airport search.
 
| Route | Method | Description |
|---|---|---|
| `/api/airports/search?q=` | GET | Returns up to 8 matching airports as JSON |
 
**Calls:** `AirportTableAccess.searchAirports()`

 
#### `bookingRoutes()`

Handles passenger submission and booking state transitions.

**Calls:** `AuthService.requireBooking()`, `PassengerTableAccess`, `BookingTableAccess`, `BookingSegmentTableAccess`.


#### `seatSelectionRoutes()`

Manages the seat selection UI and writes seat assignments.

**Helper classes:**
- `SeatsModelParams`: page view model
- `SeatLayout`: seat grid structure
**Calls:** `SeatTableAccess`, `SeatAssignmentTableAccess`.



#### `paymentRoutes()`

Gets payment details and updates booking and payment tables.

**Calls:** `PaymentTableAccess`, `BookingTableAccess`, `PointsService`.



#### `confirmationRoutes()`

Renders the booking confirmation page.

**Calls:** `BookingTableAccess`, `PassengerTableAccess`, `FlightTableAccess`.


#### `complaintsRoutes()`

Handles user complaint submission.

**Calls:** `ComplaintTableAccess`.


#### `changeRequestRoutes()`

Manages user and staff change requests.

**Helper classes:**
- `BookingChangeModelParams`: view model for change request page
- `CurrentFlightInfo`: current flight data for the request
- `BookingChangeParams`: submitted change parameters
**Calls:** `ChangeRequestTableAccess`, `FlightTableAccess`, `BookingSegmentTableAccess`.


#### `staffBookingsRoutes()`

Staff-side booking management and overrides.

**Helper class:** `FullBookingInput`: full booking input used by staff to create or edit bookings manually.


#### `staffNotificationsRoutes()`

Staff views for change requests and notifications.

**Helper class:** `ChangeRequestAliases`: aliased field names for difficult join queries.


### 2.3 Service Logic
 
---
 
#### `AuthService` (object)

Encapsulates user registration, login, and session guards.

| Member | Description |
|---|---|
| `register(email, password, firstName, lastName)` | Creates a new user account; hashes password via `PasswordUtil` |
| `login(email, password)` | Validates details; returns a `UserSession` on success |
| `requireUser(call)` | Security check guard; returns `(UserSession, userId)` or redirects to login |
| `requireBooking(call, requireSearch)` | Returns active `BookingSession`; optionally validates that search data is present |
 
**Depends on:** `UserTableAccess`, `UserTable`, `PasswordUtil`.



#### `StaffAuthService` (object)

Mirrors `AuthService` for staff accounts.

| Member | Description |
|---|---|
| `register(email, password, firstName, lastName, role)` | Creates a new staff account |
| `login(email, password)` | Validates staff credentials; returns a `StaffSession` |

**Depends on:** `StaffTableAccess`, `PasswordUtil`.


#### `PointsService` (object)

Provides interface for easy points manipulation.

| Member | Description |
|---|---|
| `getBalance(userId)` | Returns current points balance for a user |
| `awardPointsForBooking(userId, bookingId, amountPaid, milesEarnRate)` | Calculates and records earned points |
| `calculatePointsEarned(amountPaid, milesEarnRate)` | Pure calculation: `amountPaid × milesEarnRate` |
| `calculateRedemption(userId, bookingTotal)` | Returns maximum redeemable amount for current balance |
| `redeemPoints(userId, bookingId, pointsToRedeem, bookingTotal)` | Deducts points and records the transaction |
 
**Depends on:** `PointsTableAccess`.


#### `AirportImportService`

Bulk-imports airport data from the AviationStack API.

| Member | Description |
|---|---|
| `importAllAirports()` | Paginates through the API and upserts each airport |

**Depends on:** `AviationStackClient`, `AirportTableAccess`.



#### `FlightImportService`

Bulk-imports flight data from the AviationStack API.

| Member | Description |
|---|---|
| `importAllFlights()` | Orchestrates the full import pipeline |
| `fetchAllFlights()` | Retrieves all pages from the API |
| `validateFlight(flight)` | Checks that origin and destination IATAs exist in the database |
| `insertFlight(flight)` | Persists a validated flight record |

**Depends on:** `AviationStackClient`, `AirportTableAccess`, `FlightTableAccess`, `FlightTable`.


### Data Access
 
---
 
All access classes follow a consistent pattern (_defined in the coding conventions file_). Common functions shared across most classes are as follows:
 
| Member | Description |
|---|---|
| `getAll()` | Returns all records in the table |
| `getByAttribute(column, value)` | Generic single-column filter query |
| `create...(fields)` | Inserts a new record |
| `deleteByID(id)` | Deletes a record by primary key |
| `updateRecordByAttribute(id, column, value)` | Generic single-column update by ID |

Each class wraps its queries in Exposed `transaction { }` blocks and maps `ResultRow` objects to domain model instances.



#### `AirportTableAccess`

| Additional member | Description |
|---|---|
| `searchAirports(query)` | LIKE search across IATA code, city, and name; returns up to 8 results sorted by match quality |
| `getAirportCodeByOrigin(origin)` | Returns the IATA code for the first fuzzy match on a string |
| `getCityByOrigin(origin)` | Returns the city name for the first fuzzy match |
| `upsertByIata(airport)` | Insert or update based on IATA code; used during data import |



#### `FlightTableAccess`
 
| Additional member | Description |
|---|---|
| `getFlightsAroundDate(origin, destination, date)` | Complex join query across `FlightTable`, `FlightFareTable`, `FareClassTable`, and `AirportTable`; returns `List<FlightWithFares>` |



#### `UserTableAccess`
 
| Additional member | Description |
|---|---|
| `findByEmail(email)` | Returns a `User` by email address; used by `AuthService` during login |



#### `PointsTableAccess`

| Additional member | Description |
|---|---|
| `getBalance(userId)` | Reads from `UserPointsTable` |
| `addTransaction(userId, bookingId, points, type)` | Writes to `PointsTransactionTable` and updates `UserPointsTable` |



#### Other access classes
 
The following classes expose only the common interface described above, performing straightforward CRUD operations against their respective tables:
 
`BookingTableAccess`   `BookingSegmentTableAccess`   `PassengerTableAccess`   `PaymentTableAccess`   `SeatTableAccess`   `SeatAssignmentTableAccess`   `FareClassTableAccess`   `FlightFareTableAccess`   `StaffTableAccess`   `ComplaintTableAccess`   `NotificationTableAccess`   `ChangeRequestTableAccess`


 
### Database Schema
 
---
 
All table objects extend Exposed's `Table` and are defined in `Tables.kt`. Each object maps directly to one SQL table (_more details available in the database design file_).
 

#### `AirportTable`
 
| Column | Type | Notes |
|---|---|---|
| `airport_id` | Int (PK, auto) | |
| `iata_code` | Varchar | Unique index |
| `name` | Varchar (nullable) | |
| `city` | Varchar (nullable) | |
| `country` | Varchar (nullable) | |


#### `FlightTable`
 
| Column | Type | Notes |
|---|---|---|
| `flight_id` | Int (PK, auto) | |
| `flight_number` | Int (nullable) | |
| `origin_airport` | Int | FK → `AirportTable.airport_id` |
| `destination_airport` | Int | FK → `AirportTable.airport_id` |
| `scheduled_departure_time` | Varchar (nullable) | |
| `scheduled_arrival_time` | Varchar (nullable) | |
| `status` | Varchar | Default: `"scheduled"` |
| `capacity` | Int (nullable) | |
 

#### `FareClassTable`
 
Stores fare class metadata.
 
| Column | Type | Notes |
|---|---|---|
| `fare_class_id` | Int (PK, auto) | |
| `class_code` | Varchar | Unique index |
| `cabin_class` | Varchar (nullable) | e.g. `"economy"`, `"business"` |
| `display_name` | Varchar (nullable) | |
| `refundable` | Int | 0 or 1 |
| `advance_seat_selection` | Int | 0 or 1 |
| `priority_checkin` | Int | 0 or 1 |
| `lounge_access` | Int | 0 or 1 |
| `carry_on_weight_kg` | Int | |
| `checked_baggage_pieces` | Int | |
| `miles_earn_rate` | Double | Multiplier for points calculation |
| `minimum_miles_for_booking` | Int (nullable) | Awards-only fares |
| `description` | Text (nullable) | |
 
 
#### `FlightFareTable`
 
Junction table linking a flight to a fare class with pricing.
 
| Column | Type | Notes |
|---|---|---|
| `flight_fare_id` | Int (PK, auto) | |
| `flight_id` | Int | FK → `FlightTable` |
| `fare_class_id` | Int | FK → `FareClassTable` |
| `price` | Double | |
| `currency` | Varchar | Default: `"GBP"` |
| `seats_available` | Int | |
| `sale_start` | Varchar (nullable) | |
| `sale_end` | Varchar (nullable) | |
 
 
#### `UserTable`
 
| Column | Type | Notes |
|---|---|---|
| `user_id` | Int (PK, auto) | |
| `email` | Varchar | Unique index |
| `password_hash` | Varchar (nullable) | BCrypt |
| `first_name` / `last_name` | Varchar (nullable) | |
| `phone_number` | Varchar (nullable) | |
| `date_of_birth` | Varchar (nullable) | |
| `created_at` | Varchar | |
| `account_status` | Varchar | Default: `"active"` |

 
#### `BookingTable`
 
| Column | Type | Notes |
|---|---|---|
| `booking_id` | Int (PK, auto) | |
| `user_id` | Int (nullable) | FK → `UserTable` |
| `booking_reference` | Varchar | Unique index |
| `payment_id` | Int (nullable) | Unique; FK → `PaymentTable` |
| `created_at` | Varchar | |
| `booking_status` | Varchar | Default: `"pending"` |
| `cancelled_at` | Varchar (nullable) | |
| `amendable` | Int | Default: 1 |

 
#### `PaymentTable`
 
| Column | Type | Notes |
|---|---|---|
| `payment_id` | Int (PK, auto) | |
| `booking_id` | Int | FK → `BookingTable` (unique) |
| `amount` | Double (nullable) | |
| `payment_method` | Varchar (nullable) | |
| `payment_status` | Varchar | Default: `"pending"` |
| `paid_at` | Varchar (nullable) | |
| `currency` | Varchar | Default: `"GBP"` |

 
#### `PassengerTable`
 
| Column | Type | Notes |
|---|---|---|
| `passenger_id` | Int (PK, auto) | |
| `booking_id` | Int (nullable) | FK → `BookingTable` |
| `email` | Varchar (nullable) | |
| `checked_in` | Int | Default: 0 |
| `title` / `first_name` / `last_name` | Varchar (nullable) | |
| `date_of_birth` | Varchar (nullable) | |
| `gender` | Varchar (nullable) | |
| `nationality` | Varchar (nullable) | |
| `document_type` / `document_number` / `document_country` / `document_expiry` | Varchar (nullable) | Travel document fields |

 
#### `BookingSegmentTable`
 
Junction table linking a booking to a specific flight and fare.
 
| Column | Type | Notes |
|---|---|---|
| `booking_segment_id` | Int (PK, auto) | |
| `booking_id` | Int | FK → `BookingTable` |
| `flight_id` | Int | FK → `FlightTable` |
| `flight_fare_id` | Int | FK → `FlightFareTable` |

 
#### `SeatTable`
 
| Column | Type | Notes |
|---|---|---|
| `seat_id` | Int (PK, auto) | |
| `flight_id` | Int | FK → `FlightTable` |
| `seat_code` | Varchar | e.g. `"14A"` |
| `cabin_class` | Varchar (nullable) | |
| `position` | Varchar (nullable) | e.g. `"window"`, `"aisle"` |
| `extra_legroom` | Int | 0 or 1 |
| `exit_row` | Int | 0 or 1 |
| `reduced_mobility` | Int | 0 or 1 |
| `status` | Varchar | Default: `"available"` |

 
#### `SeatAssignmentTable`
 
| Column | Type | Notes |
|---|---|---|
| `seat_assignment_id` | Int (PK, auto) | |
| `passenger_id` | Int | FK → `PassengerTable` (unique) |
| `booking_segment_id` | Int | FK → `BookingSegmentTable` |
| `seat_id` | Int (nullable) | FK → `SeatTable`; null if unassigned |

 
#### `StaffTable`
 
| Column | Type | Notes |
|---|---|---|
| `staff_id` | Int (PK, auto) | |
| `email` | Varchar | Unique index |
| `password_hash` | Varchar (nullable) | |
| `first_name` / `last_name` | Varchar (nullable) | |
| `role` | Varchar (nullable) | e.g. `"admin"`, `"agent"` |

 
#### `ComplaintTable`
 
| Column | Type | Notes |
|---|---|---|
| `complaint_id` | Int (PK, auto) | |
| `user_id` | Int (nullable) | FK → `UserTable` |
| `type` | Varchar (nullable) | |
| `message` | Text (nullable) | |
| `status` | Varchar | Default: `"open"` |
| `handled_by_staff_id` | Int (nullable) | FK → `StaffTable` |

 
#### `NotificationTable`
 
| Column | Type | Notes |
|---|---|---|
| `notification_id` | Int (PK, auto) | |
| `user_id` | Int (nullable) | FK → `UserTable` |
| `type` | Varchar (nullable) | |
| `message` | Text (nullable) | |
| `created_at` | Varchar | |
| `read_at` | Varchar (nullable) | Null until the user reads it |

 
#### `ChangeRequestTable`
 
| Column | Type | Notes |
|---|---|---|
| `change_request_id` | Int (PK, auto) | |
| `user_id` | Int | |
| `booking_id` | Int | |
| `booking_segment_id` | Int | |
| `current_flight_id` | Int (nullable) | |
| `requested_flight_id` | Int (nullable) | |
| `requested_seat_id` | Int (nullable) | |
| `reason` | Text (nullable) | |
| `status` | Varchar | `"pending"` / `"approved"` / `"rejected"` / `"cancelled"` |

 
#### `UserPointsTable`
 
| Column | Type | Notes |
|---|---|---|
| `user_points_id` | Int (PK, auto) | |
| `user_id` | Int | FK → `UserTable` |
| `balance` | Int | Current points balance |


#### `PointsTransactionTable`
 
| Column | Type | Notes |
|---|---|---|
| `transaction_id` | Int (PK, auto) | |
| `user_id` | Int | FK → `UserTable` |
| `booking_id` | Int (nullable) | Associated booking |
| `points` | Int | Positive = earned, negative = redeemed |
| `type` | Varchar | e.g. `"earn"`, `"redeem"` |
| `created_at` | Varchar | |

 
### Domain Models

All domain models are plain Kotlin `data class` instances. They have no behaviour and serve purely as typed containers for data.

 
#### Persistent entity models
 
These map 1:1 to database table rows.

| Class | Description |
|---|---|
| `User` | Registered user account |
| `Airport` | Airport with IATA code, name, city, and country; serialisable for JSON API responses |
| `Flight` | A scheduled flight between two airports |
| `FareClass` | A named cabin/service tier with feature flags and pricing multiplier |
| `FlightFare` | A fare offering on a specific flight at a specific price |
| `Booking` | A booking record tied to a user |
| `BookingSegment` | One flight leg within a booking |
| `Passenger` | A passenger record attached to a booking |
| `Payment` | A payment record attached to a booking |
| `Seat` | A physical seat on a specific flight |
| `SeatAssignment` | The assignment of a passenger/segment to a seat |
| `Staff` | A staff account with role |
| `Complaint` | A user complaint |
| `Notification` | A notification delivered to a user |
| `ChangeRequest` | A request to amend a booking segment |
| `UserPoints` | Current loyalty balance for a user |
| `PointsTransaction` | A single points earn or redeem event |

 
#### View/Transfer models
 
These are used within route handlers and services.
 
| Class | Description |
|---|---|
| `FlightWithFares` | A flight result with its list of `FareOption` objects added; exposes `cheapestFare` as a computed property |
| `FareOption` | A simplified, display-ready representation of a fare for the search results page |
| `PassengerInput` | Raw form data for a single passenger, before database insertion |
| `FlightSearch` | Form input data from the home page search widget |


#### Session models
 
Stored as Ktor session cookies. Shared across all route handlers for a given user or staff session.
 
| Class | Fields | Description |
|---|---|---|
| `UserSession` | `userEmail`, `firstName` | Identifies the logged-in user for route security |
| `StaffSession` | `staffEmail` | Identifies the logged-in staff member |
| `BookingSession` | `bookingId`, `outboundFlightId`, `outboundFareId`, `returnFlightId`, `returnFareId`, `search` | Tracks the entire in-progress booking state across multiple route steps |

 
### External Integration

 
#### `AviationStackClient`
 
HTTP client for the AviationStack external aviation data API.
 
| Member | Description |
|---|---|
| `getAirports(limit, offset)` | Returns a paginated `AirportApiResponse` |
| `getFlights(limit, offset)` | Returns a paginated `FlightApiResponse` |
 
Holds API credentials and the base URL. Used only by `AirportImportService` and `FlightImportService`.

 
#### API response models
 
These are deserialised from AviationStack JSON responses.
 
| Class | Description |
|---|---|
| `AirportApiResponse` | Top-level response wrapper containing a list of `ApiAirport` and a `Pagination` |
| `FlightApiResponse` | Top-level response wrapper containing a list of `ApiFlight` and a `Pagination` |
| `Pagination` | Offset/limit/total metadata for paginated API results |
| `ApiAirport` | External representation of an airport (mapped to internal `Airport`) |
| `ApiFlight` | External representation of a flight (mapped to internal `Flight`) |
| `ApiFlightEndpoint` | Departure or arrival sub-object within `ApiFlight` |
| `ApiFlightInfo` | Flight number/IATA sub-object within `ApiFlight` |
| `ApiAircraft` | Aircraft metadata sub-object within `ApiFlight` |

 
## Relationship Summary
 
---
 
```

Application
  └─ registers ──> all route modules
  └─ calls ──────> DBFactory.init()
 
DBFactory
  └─ creates ────> all *Table objects
 
Route modules
  └─ call ───────> AuthService / StaffAuthService
  └─ call ───────> PointsService (payment routes)
  └─ call ───────> *TableAccess classes (directly for data retrieval)
  └─ read/write ─> UserSession / StaffSession / BookingSession (cookies)
 
AuthService
  └─ uses ───────> UserTableAccess, PasswordUtil
 
StaffAuthService
  └─ uses ───────> StaffTableAccess, PasswordUtil
 
PointsService
  └─ uses ───────> PointsTableAccess
 
AirportImportService / FlightImportService
  └─ uses ───────> AviationStackClient
  └─ writes via ─> AirportTableAccess / FlightTableAccess
 
*TableAccess
  └─ queries ────> corresponding *Table (via Exposed ORM)
  └─ maps to ────> domain model data classes
 
FlightTableAccess
  └─ joins across ─> FlightTable + FlightFareTable + FareClassTable + AirportTable
  └─ returns ──────> List<FlightWithFares>

```