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
<html><head></head><body><pre><code>Table airport {  
    airport_id integer [primary key]  
  iata_code varchar [unique, not null, note: "e.g JFK"]  
  name varchar [note: "e.g London Heathrow"]  
  city varchar  
  country varchar  
}
</code></pre>
<p>Here's the formatted version:</p>
<hr>
<h1>✈️ Database Schema</h1>
<h2>Tables</h2>
<h3><code>airport</code></h3>

Column | Type | Constraints
-- | -- | --
airport_id | integer | PRIMARY KEY
iata_code | varchar | UNIQUE, NOT NULL — e.g. JFK
name | varchar | e.g. London Heathrow
city | varchar |  
country | varchar |  


<hr>
<h2>Relationships</h2>
<pre><code>flight.origin_airport          → airport.airport_id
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
complaint.user_id              → user.user_id
complaint.handled_by_staff_id  → staff.staff_id
</code></pre></body></html>