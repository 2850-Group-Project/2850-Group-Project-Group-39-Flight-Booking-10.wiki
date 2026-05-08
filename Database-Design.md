# Current DB Design

<img alt="current DB" src="https://github.com/user-attachments/assets/30a587ba-f9e0-4691-a7a2-1a2b4a62bc15" />

## Initial DB Design 

<img alt="initial DB" src="https://github.com/user-attachments/assets/90e2b5d6-2aa1-4253-9c17-8fcf490e2437" />

## Info - Querying the DB

- SQLite construction can be found in the SQLiteQueries.sql file in src/
- Make sure you have the SQLite package/extension installed
- Write queries in SQLiteQueries.sql file and hit CTRL+SHIFT+Q to run query on database

---

## Info - Justification for using DSL

- We choose to use this implementation due to the simplicity of querying the database via the exposed library functions available
- This abstraction also make the routes simpler (no longer passing SQL via requests, rather letting the respective classes handle it)

## Info - Kotlin DSL Abstraction (exposed library)

- Instead of accessing each table using SQL queries (which are cumbersome and easy to make mistakes)
- We instead create abstractions over each table in the form of classes
- Each table is treated rather as a class with functions (involving transactions via the exposed library) as sub-functions of that class
- Then, rather than using SQL queries, we simply instantiate the classes and use their respectively defined functions

## Structure

- Each table in the database has a respective TABLENAME.kt file which contains the respective table class
- There are models (acting as records) which transform data to and from SQL transaction return types so that we can use them in the classes

---

## Tables

### `airport`
| Column | Type | Constraints |
|---|---|---|
| `airport_id` | integer | PRIMARY KEY |
| `iata_code` | varchar | UNIQUE, NOT NULL — e.g. `JFK` |
| `name` | varchar | e.g. `London Heathrow` |
| `city` | varchar | |
| `country` | varchar | |

---

### `flight`
| Column | Type | Constraints |
|---|---|---|
| `flight_id` | integer | PRIMARY KEY |
| `flight_number` | integer | |
| `origin_airport` | integer | FK → `airport.airport_id` |
| `destination_airport` | integer | FK → `airport.airport_id` |
| `scheduled_departure_time` | timestamp | |
| `scheduled_arrival_time` | timestamp | |
| `status` | varchar | |
| `capacity` | integer | |

---

### `booking`
| Column | Type | Constraints |
|---|---|---|
| `booking_id` | integer | PRIMARY KEY |
| `user_id` | integer | FK → `user.user_id` |
| `booking_reference` | varchar | UNIQUE |
| `payment_id` | integer | UNIQUE, FK → `payment.payment_id` |
| `created_at` | timestamp | DEFAULT `now()` |
| `booking_status` | varchar | e.g. `pending`, `confirmed`, `cancelled` |
| `cancelled_at` | timestamp | |
| `amendable` | bool | DEFAULT `true` |

---

### `booking_segment`
| Column | Type | Constraints |
|---|---|---|
| `booking_segment_id` | integer | PRIMARY KEY |
| `booking_id` | integer | NOT NULL, FK → `booking.booking_id` |
| `flight_id` | integer | NOT NULL, FK → `flight.flight_id` |
| `flight_fare_id` | integer | NOT NULL, FK → `flight_fare.flight_fare_id` |

---

### `passenger`
| Column | Type | Constraints |
|---|---|---|
| `passenger_id` | integer | PRIMARY KEY |
| `booking_id` | integer | FK → `booking.booking_id` |
| `email` | varchar | |
| `checked_in` | bool | DEFAULT `false` |
| `title` | varchar | e.g. `Mr`, `Mrs`, `Dr` |
| `first_name` | varchar | |
| `last_name` | varchar | |
| `date_of_birth` | date | |
| `gender` | varchar | As per travel document |
| `nationality` | varchar | e.g. `GB`, `US` |
| `document_type` | varchar | `passport`, `national_id`, `residence_permit` |
| `document_number` | varchar | |
| `document_country` | varchar | Issuing country, ISO 3166-1 alpha-2 |
| `document_expiry` | date | |

---

### `seat_assignment`
| Column | Type | Constraints |
|---|---|---|
| `seat_assignment_id` | integer | PRIMARY KEY |
| `passenger_id` | integer | UNIQUE, FK → `passenger.passenger_id` |
| `booking_segment_id` | integer | UNIQUE, FK → `booking_segment.booking_segment_id` |
| `seat_id` | integer | FK → `seat.seat_id` |

---

### `seat`
| Column | Type | Constraints |
|---|---|---|
| `seat_id` | integer | PRIMARY KEY |
| `flight_id` | integer | NOT NULL, FK → `flight.flight_id` |
| `seat_code` | varchar | NOT NULL — e.g. `14A`, `2F` |
| `cabin_class` | varchar | `Economy`, `Business`, `First` |
| `position` | varchar | `window`, `middle`, `aisle` |
| `extra_legroom` | boolean | DEFAULT `false` |
| `exit_row` | boolean | DEFAULT `false` |
| `reduced_mobility` | boolean | DEFAULT `false` |
| `status` | varchar | DEFAULT `available` — `available`, `occupied`, `blocked` |

---

### `fare_class`
| Column | Type | Constraints |
|---|---|---|
| `fare_class_id` | integer | PRIMARY KEY |
| `class_code` | varchar | UNIQUE — e.g. `Y`, `J`, `F` |
| `cabin_class` | varchar | `Economy`, `Premium Economy`, `Business`, `First` |
| `display_name` | varchar | e.g. `Economy Standard`, `Business Flex` |
| `refundable` | boolean | DEFAULT `false` |
| `cancel_protocol` | varchar | DEFAULT `free cancellation` |
| `advance_seat_selection` | boolean | DEFAULT `false` |
| `priority_checkin` | boolean | DEFAULT `false` |
| `priority_boarding` | boolean | DEFAULT `false` |
| `lounge_access` | boolean | DEFAULT `false` |
| `carry_on_allowed` | boolean | DEFAULT `true` |
| `carry_on_weight_kg` | integer | DEFAULT `7` |
| `checked_baggage_pieces` | integer | DEFAULT `0` |
| `checked_baggage_weight_kg` | integer | DEFAULT `0` |
| `miles_earn_rate` | decimal(3,2) | DEFAULT `1.0` |
| `minimum_miles_for_booking` | integer | |
| `description` | text | |
| `created_at` | timestamp | DEFAULT `now()` |
| `updated_at` | timestamp | DEFAULT `now()` |
| `colour` | varchar | DEFAULT `#6366f1` |

---

### `flight_fare`
| Column | Type | Constraints |
|---|---|---|
| `flight_fare_id` | integer | PRIMARY KEY |
| `flight_id` | integer | NOT NULL, FK → `flight.flight_id` |
| `fare_class_id` | integer | NOT NULL, FK → `fare_class.fare_class_id` |
| `price` | decimal(10,2) | NOT NULL |
| `currency` | varchar | DEFAULT `GBP` |
| `seats_available` | integer | NOT NULL |
| `sale_start` | timestamp | |
| `sale_end` | timestamp | |

---

### `user`
| Column | Type | Constraints |
|---|---|---|
| `user_id` | integer | PRIMARY KEY |
| `email` | varchar | UNIQUE |
| `password_hash` | varchar | |
| `first_name` | varchar | |
| `last_name` | varchar | |
| `phone_number` | varchar | |
| `date_of_birth` | date | |
| `created_at` | timestamp | DEFAULT `now()` |
| `account_status` | varchar | DEFAULT `active` — `active`, `suspended` |

---

### `payment`
| Column | Type | Constraints |
|---|---|---|
| `payment_id` | integer | PRIMARY KEY |
| `booking_id` | integer | UNIQUE, FK → `booking.booking_id` |
| `amount` | decimal(10,2) | |
| `payment_method` | varchar | e.g. `debit`, `credit`, `paypal` |
| `payment_status` | varchar | `pending`, `paid`, `refunded` |
| `paid_at` | timestamp | |
| `provider_reference` | varchar | e.g. `Halifax` |
| `currency` | varchar | DEFAULT `GBP` |

---

### `notification`
| Column | Type | Constraints |
|---|---|---|
| `notification_id` | integer | PRIMARY KEY |
| `user_id` | integer | FK → `user.user_id` |
| `type` | varchar | |
| `message` | text | |
| `created_at` | timestamp | DEFAULT `now()` |
| `read_at` | timestamp | |

---

### `staff`
| Column | Type | Constraints |
|---|---|---|
| `staff_id` | integer | PRIMARY KEY |
| `email` | varchar | UNIQUE |
| `password_hash` | varchar | |
| `first_name` | varchar | |
| `last_name` | varchar | |
| `phone_number` | varchar | |
| `role` | varchar | |
| `created_at` | timestamp | DEFAULT `now()` |

---

### `complaint`
| Column | Type | Constraints |
|---|---|---|
| `complaint_id` | integer | PRIMARY KEY |
| `user_id` | integer | FK → `user.user_id` |
| `type` | varchar | |
| `message` | text | |
| `created_at` | timestamp | |
| `status` | varchar | |
| `handled_by_staff_id` | integer | FK → `staff.staff_id` |

---

### `change_request` (NEW)
| Column | Type | Constraints |
|---|---|---|
| `change_request_id` | integer | PRIMARY KEY |
| `user_id` | integer | NOT NULL, FK → `user.user_id` |
| `booking_id` | integer | NOT NULL, FK → `booking.booking_id` |
| `booking_segment_id` | integer | NOT NULL, FK → `booking_segment.booking_segment_id` |
| `current_flight_id` | integer | FK → `flight.flight_id` |
| `requested_flight_id` | integer | FK → `flight.flight_id` |
| `requested_seat_id` | integer | FK → `seat.seat_id` |
| `reason` | text | Optional user reason |
| `status` | varchar | DEFAULT `pending` — `pending`, `approved`, `rejected`, `cancelled`, `complete` |
| `created_at` | timestamp | DEFAULT `now()` |
| `updated_at` | timestamp | DEFAULT `now()` |

---

### `complaint_response`
| Column | Type | Constraints |
|---|---|---|
| `response_id` | integer | PRIMARY KEY |
| `complaint_id` | integer | NOT NULL, FK → `complaint.complaint_id` |
| `staff_id` | integer | NOT NULL, FK → `staff.staff_id` |
| `message` | text | NOT NULL |
| `created_at` | timestamp | DEFAULT `now()` |
| `viewed` | integer | DEFAULT `0` |

---

### `user_points`
| Column | Type | Constraints |
|---|---|---|
| `user_points_id` | integer | PRIMARY KEY |
| `user_id` | integer | UNIQUE, FK → `user.user_id` |
| `membership_status` | varchar | DEFAULT `Bronze` |
| `balance` | integer | NOT NULL, DEFAULT `0` |
| `total_points_earned` | integer | DEFAULT `0` |

---

### `points_transaction`
| Column | Type | Constraints |
|---|---|---|
| `points_transaction_id` | integer | PRIMARY KEY |
| `user_id` | integer | FK → `user.user_id` |
| `booking_id` | integer | FK → `booking.booking_id` |
| `type` | varchar | NOT NULL — `earn`, `redeem`, `expire`, `adjust` |
| `points` | integer | NOT NULL — positive = earned, negative = redeemed |
| `balance_after` | integer | NOT NULL |
| `description` | varchar | |
| `created_at` | varchar | NOT NULL |

---

## Relationships

```
flight.origin_airport          → airport.airport_id
flight.destination_airport     → airport.airport_id

booking_segment.flight_id      → flight.flight_id
booking_segment.booking_id     → booking.booking_id
booking_segment.flight_fare_id → flight_fare.flight_fare_id

seat_assignment.passenger_id        → passenger.passenger_id
seat_assignment.booking_segment_id  → booking_segment.booking_segment_id
seat_assignment.seat_id             → seat.seat_id

passenger.booking_id  → booking.booking_id
booking.user_id       → user.user_id
booking.payment_id    → payment.payment_id
payment.booking_id    → booking.booking_id

flight_fare.flight_id     → flight.flight_id
flight_fare.fare_class_id → fare_class.fare_class_id

seat.flight_id → flight.flight_id

notification.user_id → user.user_id
complaint.user_id             → user.user_id
complaint.handled_by_staff_id → staff.staff_id

change_request.user_id            → user.user_id
change_request.booking_id         → booking.booking_id
change_request.booking_segment_id → booking_segment.booking_segment_id
change_request.current_flight_id  → flight.flight_id
change_request.requested_flight_id→ flight.flight_id
change_request.requested_seat_id  → seat.seat_id

complaint_response.complaint_id → complaint.complaint_id
complaint_response.staff_id     → staff.staff_id

user_points.user_id             → user.user_id

points_transaction.user_id      → user.user_id
points_transaction.booking_id   → booking.booking_id

```

---

## New Addition - `change_request` (Design Rationale)

- **Why it is needed:** We identified that allowing users to directly modify `booking` / `booking_segment` records from the user-facing My Bookings page would break the intended permission model. Booking changes (flight reassignment, seat reassignment) are operational actions that should remain staff-controlled.
- **What it represents:** `change_request` stores a user-submitted amendment request linked to a specific booking and booking segment, capturing the user’s intended changes (flight and/or seat) without mutating the underlying booking data immediately.
- **Key design points:**
    - Each request has a unique `change_request_id` and is tied to ownership via `user_id`.
    - The request references both the current booking context (`booking_id`, `booking_segment_id`, `current_flight_id`) and the desired target (`requested_flight_id`, `requested_seat_id`).
    - A `status` column supports an approval workflow so staff can review and progress the request (e.g., `pending` → `approved/rejected` → `complete`), while users can also withdraw via `cancelled`.
    - `created_at` / `updated_at` enable auditing and make it clear when a request was submitted or processed.
- **How it is used in the system:**
    - User-side: a “Change” action creates a `change_request` record rather than editing bookings directly.
    - Staff-side: the Notifications page lists `change_request` records, allows filtering by request id, and allows updating status (and deletion when appropriate).

---

## New Addition - `user_points` + `points_transaction` (Loyalty Points)

<img alt="user_points and points_transaction DB diagram" src="https://github.com/user-attachments/assets/4605ef34-1208-4345-8654-82c580155606" />

### `points_transaction` (NEW)
Column | Type | Constraints
-- | -- | --
points_transaction_id | integer | PRIMARY KEY
user_id | integer | FK → user.user_id
booking_id | integer | FK → booking.booking_id
type | varchar(20) | NOT NULL
points | integer | NOT NULL
balance_after | integer | NOT NULL
description | varchar(255) |  
created_at | varchar(50) | NOT NULL

### `user_points` (NEW)
Column | Type | Constraints
-- | -- | --
user_points_id | integer | PRIMARY KEY
user_id | integer | UNIQUE, FK → user.user_id
balance | integer | NOT NULL, DEFAULT 0

- **Why it is needed:** Loyalty points are important to the system as whole as well as being important to the user stories, that relate to users wanting bonuses - or some rewarding metric - for their travels. The points system (enabled by the `user_points` table) allows users to earn points based on the amount of money that they have spent on a ticket. The amount of points earned per pound can be increased by a custom `mile_earn_rate` found in the fare classes. These points can then be spent by users to earn a discount on future tickets. In cases where multiple users might be using the same booking account, it is important to track how these points are being spent, thus the necessity for the `points_transaction` table. Both tables are directly linked to the user and the bookings.
- **What it represents:** `user_points` stores the currently accumulated points earned by the users through purchases of booking tickets. `points_transaction` acts records each points transaction.
- **Key design points:** 
    - `user_points` is the main access point for all points related queries.
    - `points_transaction` provides audit of all changes to user points.
    - `type` tells us what happened to the points.
- **How it is used in the system:**
    - When a booking is complete, users are rewarded points per pound spent.
    - When points are redeemed at the payment page, a discount is applied to the final price.
    - User profile displays current point balance, as well as point transaction history.
    - All these work together to provide an incentive for the users to remain on our site.


