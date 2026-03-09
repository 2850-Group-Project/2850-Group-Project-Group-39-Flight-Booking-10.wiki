<img alt="Untitled(1)" src="https://github.com/user-attachments/assets/90e2b5d6-2aa1-4253-9c17-8fcf490e2437" />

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

## Database Construction

Table airport {  
    airport_id integer [primary key]  
  iata_code varchar [unique, not null, note: "e.g JFK"]  
  name varchar [note: "e.g London Heathrow"]  
  city varchar  
  country varchar  
}  

Table flight {  
  flight_id integer [primary key]  
  flight_number integer  
  origin_airport integer  
  destination_airport integer  
  scheduled_departure_time timestamp  
  scheduled_arrival_time timestamp  
  status varchar  
  capacity integer  
}  

Table booking_segment {  
  booking_segment_id integer [primary key]  
  booking_id integer [not null]  
  flight_id integer [not null]  
  flight_fare_id integer [not null]  
}  

Table seat_assignment {  
  seat_assignment_id integer [primary key]  
  passenger_id integer [unique]  
  booking_segment_id integer [unique]  
  seat_id integer  
}  

Table passenger {  
  passenger_id integer [primary key]  
  booking_id integer  
  email varchar  

  checked_in bool [default: false, note: "users book, then asked to check in their details later/after booking to save time"]  

  title varchar [note: "Mr, Mrs, Ms, Dr, etc"]  
  first_name varchar  
  last_name varchar  
  date_of_birth date  
  gender varchar [note: "as per travel document"]  
  nationality varchar [note: "e.g GB, US"]  

  document_type varchar  [note: "passport, national_id, residence_permit"]  
  document_number varchar  
  document_country varchar [note: "issuing country, ISO 3166-1 alpha-2"]  
  document_expiry date  
}  

Table booking {  
  booking_id integer [primary key]  
  user_id integer  
  booking_reference varchar [unique]  
  payment_id integer [unique]  
  created_at timestamp [default: "now()"]  
  booking_status varchar [note: "e.g pending, confirmed, cancelled"]  
  cancelled_at timestamp  
  amendable bool [default: true]  
}  

Table user {  
  user_id integer [primary key]  
  email varchar [unique]  
  password_hash varchar  
  first_name varchar  
  last_name varchar  
  phone_number varchar  
  date_of_birth date  
  created_at timestamp [default: "now()"]  
  account_status varchar [note: "active, suspended", default: "active"]  
}  

Table payment {  
  payment_id integer [primary key]  
  booking_id integer [unique]  
  amount decimal(10,2)  
  payment_method varchar [note: "e.g debit, credit, paypal"]  
  payment_status varchar [note: "pending, paid, refunded"]  
  paid_at timestamp  
  provider_reference varchar [note: "e.g Halifax"]  
  currency varchar [default: "GBP"]  
}  

Table notification {  
  notification_id integer [primary key]  
  user_id integer  
  type varchar  
  message text  
  created_at timestamp [default: "now()"]  
  read_at timestamp  
}  

Table staff {  
  staff_id integer [primary key]  
  email varchar [unique]  
  password_hash varchar  
  first_name varchar  
  last_name varchar  
  phone_number varchar  
  role varchar  
  created_at timestamp [default: "now()"]  
}  

Table complaint {  
  complaint_id integer [primary key]  
  user_id integer  
  type varchar  
  message text  
  created_at timestamp  
  status varchar  
  handled_by_staff_id integer  
}  

Table fare_class {  
  fare_class_id integer [primary key]  
  class_code varchar [unique, note: "Industry booking code: Y, J, F, etc"]  
  cabin_class varchar [note: "Economy, Premium Economy, Business, First"]  
  display_name varchar [note: "e.g 'Economy Standard', 'Business Flex'"]  
  
  refundable boolean [default: false]  
  cancel_protocol varchar [default: "free cancelation", note: "e.g free cancellation, cancellation with fee, or no cancellation"]  
  advance_seat_selection boolean [default: false]  
  priority_checkin boolean [default: false]  
  priority_boarding boolean [default: false]  
  lounge_access boolean [default: false]  
  
  carry_on_allowed boolean [default: true]  
  carry_on_weight_kg integer [default: 7]  
  checked_baggage_pieces integer [default: 0]  
  checked_baggage_weight_kg integer [default: 0]  
  
  miles_earn_rate decimal(3,2) [default: 1.0, note: "Multiplier for miles earned"]  
  minimum_miles_for_booking integer [note: "If bookable with miles"]  
  
  description text  

  created_at timestamp [default: "now()"]  
  updated_at timestamp [default: "now()"]  
}  

Table flight_fare {  
  flight_fare_id integer [primary key]  
  flight_id integer [not null]  
  fare_class_id  integer [not null]  
  price decimal(10,2) [not null]  
  currency varchar [default: "GBP"]  
  seats_available integer [not null]  
  sale_start timestamp  
  sale_end timestamp  
}  

Table seat {  
  seat_id integer [primary key]  
  flight_id integer [not null]  
  seat_code varchar [not null, note: "e.g 14A, 2F"]  
  
  cabin_class varchar [note: "Economy, Business, First"]  
  position varchar [note: "window, middle, aisle"]  
  
  extra_legroom boolean [default: false]  
  exit_row boolean [default: false]  
  reduced_mobility boolean [default: false, note: "suitable for passengers needing assistance"]  
  
  status varchar [default: "available", note: "available, occupied, blocked"]  
}  

Ref: flight.origin_airport < airport.airport_id  
Ref: flight.destination_airport < airport.airport_id  

Ref: booking_segment.flight_id > flight.flight_id  
Ref: booking_segment.booking_id > booking.booking_id  
Ref: booking_segment.flight_fare_id > flight_fare.flight_fare_id  

Ref: seat_assignment.passenger_id > passenger.passenger_id  
Ref: seat_assignment.booking_segment_id > booking_segment.booking_segment_id  

Ref: passenger.booking_id > booking.booking_id  

Ref: booking.user_id > user.user_id  
Ref: booking.payment_id > payment.payment_id  

Ref: payment.booking_id > booking.booking_id  

Ref: notification.user_id > user.user_id  

Ref: complaint.user_id > user.user_id  
Ref: complaint.handled_by_staff_id > staff.staff_id  

Ref: flight_fare.flight_id > flight.flight_id  
Ref: flight_fare.fare_class_id > fare_class.fare_class_id  

Ref: seat.flight_id > flight.flight_id  
Ref: seat_assignment.seat_id > seat.seat_id  