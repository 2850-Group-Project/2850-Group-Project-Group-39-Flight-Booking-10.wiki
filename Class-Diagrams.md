# Class Diagram

```mermaid
classDiagram
direction TB

%% =========================
%% Core application layer
%% =========================

class Application {
  +main(args: Array<String>)
  +module()
  +testModule(testDbUrl: String)
  -configureServer()
  -initialiseDatabase(url: String?)
  -registerRoutes()
}

class DBFactory {
  +init(url: String?)
}

class Constants
class PasswordUtil

Application --> DBFactory : initialises
Application --> Constants : uses

%% =========================
%% Session / model layer
%% =========================

class UserSession
class StaffSession
class BookingSession
class FlightSearch
class FlightWithFares
class PassengerInput

Application --> UserSession : session
Application --> StaffSession : session
Application --> BookingSession : session

%% =========================
%% Route layer
%% =========================

class AuthRoutes
class StaffAuthRoutes
class PagesRoutes
class FlightRoutes
class BookingRoutes
class SeatSelectionRoutes
class PaymentRoutes
class ConfirmationRoutes
class ChangeRequestRoutes
class StaffPagesRoutes
class StaffBookingsRoutes
class StaffNotificationsRoutes

Application --> AuthRoutes : registers
Application --> StaffAuthRoutes : registers
Application --> PagesRoutes : registers
Application --> FlightRoutes : registers
Application --> BookingRoutes : registers
Application --> SeatSelectionRoutes : registers
Application --> PaymentRoutes : registers
Application --> ConfirmationRoutes : registers
Application --> ChangeRequestRoutes : registers
Application --> StaffPagesRoutes : registers
Application --> StaffBookingsRoutes : registers
Application --> StaffNotificationsRoutes : registers

%% =========================
%% Access layer
%% =========================

class UserTableAccess
class StaffTableAccess
class AirportTableAccess
class FlightTableAccess
class FlightFareTableAccess
class FareClassTableAccess
class BookingTableAccess
class BookingSegmentTableAccess
class PassengerTableAccess
class PaymentTableAccess
class SeatTableAccess
class SeatAssignmentTableAccess
class NotificationTableAccess
class ComplaintTableAccess

AuthRoutes --> UserTableAccess : login/register
AuthRoutes --> PasswordUtil : password hashing

StaffAuthRoutes --> StaffTableAccess : login/register
StaffAuthRoutes --> PasswordUtil : password hashing

PagesRoutes --> UserTableAccess : user profile
PagesRoutes --> AirportTableAccess : airport lookup
PagesRoutes --> FlightTableAccess : user flight data
PagesRoutes --> BookingTableAccess : bookings page
PagesRoutes --> BookingSegmentTableAccess : booking segments
PagesRoutes --> PassengerTableAccess : passenger info
PagesRoutes --> SeatTableAccess : seat info
PagesRoutes --> SeatAssignmentTableAccess : seat info

FlightRoutes --> AirportTableAccess : search inputs
FlightRoutes --> FlightTableAccess : search flights
FlightRoutes --> FlightFareTableAccess : fare options
FlightRoutes --> FareClassTableAccess : fare details

BookingRoutes --> BookingTableAccess : booking flow
BookingRoutes --> PassengerTableAccess : save passengers
BookingRoutes --> BookingSegmentTableAccess : segments

SeatSelectionRoutes --> FlightTableAccess : selected flight
SeatSelectionRoutes --> AirportTableAccess : route labels
SeatSelectionRoutes --> PassengerTableAccess : passenger list
SeatSelectionRoutes --> SeatTableAccess : seat map / status
SeatSelectionRoutes --> SeatAssignmentTableAccess : save seat assignment
SeatSelectionRoutes --> BookingSegmentTableAccess : segment lookup/create

PaymentRoutes --> BookingTableAccess : current booking
PaymentRoutes --> PassengerTableAccess : passenger data
PaymentRoutes --> SeatAssignmentTableAccess : selected seats
PaymentRoutes --> PaymentTableAccess : payment record

ConfirmationRoutes --> BookingTableAccess : final booking
ConfirmationRoutes --> PaymentTableAccess : payment result
ConfirmationRoutes --> PassengerTableAccess : passenger summary
ConfirmationRoutes --> SeatAssignmentTableAccess : seat summary

ChangeRequestRoutes --> BookingTableAccess : validate booking
ChangeRequestRoutes --> BookingSegmentTableAccess : validate segment
ChangeRequestRoutes --> FlightTableAccess : requested flight
ChangeRequestRoutes --> SeatTableAccess : requested seat

StaffPagesRoutes --> StaffTableAccess : current staff
StaffPagesRoutes --> FlightTableAccess : staff flight pages
StaffPagesRoutes --> AirportTableAccess : route display

StaffBookingsRoutes --> StaffTableAccess : current staff
StaffBookingsRoutes --> BookingTableAccess : manage bookings
StaffBookingsRoutes --> BookingSegmentTableAccess : manage segments
StaffBookingsRoutes --> PassengerTableAccess : manage passengers
StaffBookingsRoutes --> FlightTableAccess : reassign flights
StaffBookingsRoutes --> SeatTableAccess : manage seats
StaffBookingsRoutes --> SeatAssignmentTableAccess : manage seat assignments

StaffNotificationsRoutes --> StaffTableAccess : current staff
StaffNotificationsRoutes --> BookingTableAccess : request context
StaffNotificationsRoutes --> PassengerTableAccess : request context
StaffNotificationsRoutes --> NotificationTableAccess : notifications

%% =========================
%% Table layer
%% =========================

class AirportTable
class FlightTable
class FareClassTable
class FlightFareTable
class UserTable
class BookingTable
class PaymentTable
class PassengerTable
class BookingSegmentTable
class SeatTable
class SeatAssignmentTable
class StaffTable
class ComplaintTable
class NotificationTable
class ChangeRequestTable

UserTableAccess --> UserTable
StaffTableAccess --> StaffTable
AirportTableAccess --> AirportTable
FlightTableAccess --> FlightTable
FlightFareTableAccess --> FlightFareTable
FareClassTableAccess --> FareClassTable
BookingTableAccess --> BookingTable
BookingSegmentTableAccess --> BookingSegmentTable
PassengerTableAccess --> PassengerTable
PaymentTableAccess --> PaymentTable
SeatTableAccess --> SeatTable
SeatAssignmentTableAccess --> SeatAssignmentTable
NotificationTableAccess --> NotificationTable
ComplaintTableAccess --> ComplaintTable

%% =========================
%% Main database relationships
%% =========================

UserTable "1" --> "many" BookingTable : owns
BookingTable "1" --> "many" PassengerTable : contains
BookingTable "1" --> "many" BookingSegmentTable : contains
BookingTable "1" --> "1" PaymentTable : paid by

BookingSegmentTable "many" --> "1" FlightTable : references
BookingSegmentTable "many" --> "1" FlightFareTable : uses

FlightFareTable "many" --> "1" FlightTable : for
FlightFareTable "many" --> "1" FareClassTable : in class

FlightTable "many" --> "1" AirportTable : origin
FlightTable "many" --> "1" AirportTable : destination

SeatTable "many" --> "1" FlightTable : belongs to
SeatAssignmentTable "1" --> "1" PassengerTable : assigns
SeatAssignmentTable "1" --> "1" BookingSegmentTable : for segment
SeatAssignmentTable "many" --> "1" SeatTable : chosen seat

NotificationTable "many" --> "1" UserTable : sent to
ComplaintTable "many" --> "1" UserTable : created by
ComplaintTable "many" --> "1" StaffTable : handled by

ChangeRequestTable "many" --> "1" UserTable : requested by
ChangeRequestTable "many" --> "1" BookingTable : for booking
ChangeRequestTable "many" --> "1" BookingSegmentTable : for segment
ChangeRequestTable "many" --> "0..1" SeatTable : requested seat
ChangeRequestTable "many" --> "0..1" FlightTable : requested flight