## Class Diagram

```mermaid
classDiagram
direction TB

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

class AviationStackClient

class AuthRoutes
class StaffAuthRoutes
class PagesRoutes
class BookingRoutes
class FlightRoutes
class ChangeRequestRoutes
class SeatSelectionRoutes
class PaymentRoutes
class ConfirmationRoutes
class StaffPagesRoutes
class StaffBookingsRoutes
class StaffNotificationsRoutes

class Models {
  +UserSession
  +StaffSession
  +BookingSession
  +FlightSearch
  +FlightWithFares
  +PassengerInput
  +domain models...
}

class Tables {
  +AirportTable
  +FlightTable
  +FareClassTable
  +FlightFareTable
  +UserTable
  +BookingTable
  +PaymentTable
  +PassengerTable
  +BookingSegmentTable
  +SeatTable
  +SeatAssignmentTable
  +StaffTable
  +ComplaintTable
  +NotificationTable
  +ChangeRequestTable
}

class AirportTableAccess
class BookingSegmentTableAccess
class BookingTableAccess
class ComplaintTableAccess
class FareClassTableAccess
class FlightFareTableAccess
class FlightTableAccess
class NotificationTableAccess
class PassengerTableAccess
class PaymentTableAccess
class SeatAssignmentTableAccess
class SeatTableAccess
class StaffTableAccess
class UserTableAccess

class AirportImportService

%% Core app wiring
Application --> DBFactory : initialises
Application --> AuthRoutes : registers
Application --> StaffAuthRoutes : registers
Application --> PagesRoutes : registers
Application --> BookingRoutes : registers
Application --> FlightRoutes : registers
Application --> ChangeRequestRoutes : registers
Application --> SeatSelectionRoutes : registers
Application --> PaymentRoutes : registers
Application --> ConfirmationRoutes : registers
Application --> StaffPagesRoutes : registers
Application --> StaffBookingsRoutes : registers
Application --> StaffNotificationsRoutes : registers
Application --> Models : uses sessions/models

%% Utility / config
Application --> Constants : uses
AuthRoutes --> PasswordUtil : uses
StaffAuthRoutes --> PasswordUtil : uses

%% API / service
AirportImportService --> AviationStackClient : uses
AirportImportService --> AirportTableAccess : writes imported data

%% Routes -> access layer
AuthRoutes --> UserTableAccess : authenticates users
StaffAuthRoutes --> StaffTableAccess : authenticates staff

PagesRoutes --> UserTableAccess : reads current user
PagesRoutes --> FlightTableAccess : loads flights
PagesRoutes --> AirportTableAccess : resolves airports
PagesRoutes --> BookingTableAccess : reads bookings
PagesRoutes --> BookingSegmentTableAccess : reads segments
PagesRoutes --> PassengerTableAccess : reads passengers
PagesRoutes --> SeatTableAccess : reads seats
PagesRoutes --> SeatAssignmentTableAccess : reads assignments

BookingRoutes --> BookingTableAccess : creates/updates booking flow
BookingRoutes --> PassengerTableAccess : stores passengers
BookingRoutes --> BookingSegmentTableAccess : manages segments

FlightRoutes --> FlightTableAccess : flight search
FlightRoutes --> FlightFareTableAccess : fare lookup
FlightRoutes --> FareClassTableAccess : fare class lookup
FlightRoutes --> AirportTableAccess : airport lookup

SeatSelectionRoutes --> FlightTableAccess : reads selected flight
SeatSelectionRoutes --> AirportTableAccess : reads route
SeatSelectionRoutes --> SeatTableAccess : reads seat map/status
SeatSelectionRoutes --> SeatAssignmentTableAccess : writes assignment
SeatSelectionRoutes --> BookingSegmentTableAccess : gets/creates segment
SeatSelectionRoutes --> PassengerTableAccess : reads passengers

PaymentRoutes --> PaymentTableAccess : payment records
PaymentRoutes --> BookingTableAccess : booking payment linkage
PaymentRoutes --> PassengerTableAccess : reads passenger info
PaymentRoutes --> SeatAssignmentTableAccess : reads selected seats

ConfirmationRoutes --> BookingTableAccess : confirms booking
ConfirmationRoutes --> PaymentTableAccess : confirms payment
ConfirmationRoutes --> PassengerTableAccess : reads final passenger data
ConfirmationRoutes --> SeatAssignmentTableAccess : reads final seats

ChangeRequestRoutes --> ChangeRequestTableAccess : logical ownership
ChangeRequestRoutes --> BookingTableAccess : validates booking
ChangeRequestRoutes --> BookingSegmentTableAccess : validates segment
ChangeRequestRoutes --> FlightTableAccess : checks requested flight
ChangeRequestRoutes --> SeatTableAccess : checks requested seat

StaffPagesRoutes --> StaffTableAccess : loads staff info
StaffPagesRoutes --> FlightTableAccess : loads staff flight pages
StaffPagesRoutes --> AirportTableAccess : loads routes

StaffBookingsRoutes --> BookingTableAccess : manage bookings
StaffBookingsRoutes --> BookingSegmentTableAccess : manage segments
StaffBookingsRoutes --> PassengerTableAccess : manage passengers
StaffBookingsRoutes --> SeatTableAccess : manage seats
StaffBookingsRoutes --> SeatAssignmentTableAccess : manage assignments
StaffBookingsRoutes --> FlightTableAccess : reassign flights
StaffBookingsRoutes --> StaffTableAccess : current staff

StaffNotificationsRoutes --> ChangeRequestTableAccess : reads requests
StaffNotificationsRoutes --> BookingTableAccess : request context
StaffNotificationsRoutes --> PassengerTableAccess : request context
StaffNotificationsRoutes --> StaffTableAccess : current staff

%% Access layer -> tables
AirportTableAccess --> Tables : AirportTable
BookingSegmentTableAccess --> Tables : BookingSegmentTable
BookingTableAccess --> Tables : BookingTable
ComplaintTableAccess --> Tables : ComplaintTable
FareClassTableAccess --> Tables : FareClassTable
FlightFareTableAccess --> Tables : FlightFareTable
FlightTableAccess --> Tables : FlightTable
NotificationTableAccess --> Tables : NotificationTable
PassengerTableAccess --> Tables : PassengerTable
PaymentTableAccess --> Tables : PaymentTable
SeatAssignmentTableAccess --> Tables : SeatAssignmentTable
SeatTableAccess --> Tables : SeatTable
StaffTableAccess --> Tables : StaffTable
UserTableAccess --> Tables : UserTable

%% Models / tables relationship
Models --> Tables : maps DB rows to models

%% Main domain table relationships
Tables --> Tables : UserTable "1" --> "many" BookingTable
Tables --> Tables : BookingTable "1" --> "many" PassengerTable
Tables --> Tables : BookingTable "1" --> "many" BookingSegmentTable
Tables --> Tables : BookingSegmentTable "many" --> "1" FlightTable
Tables --> Tables : FlightTable "many" --> "1" AirportTable
Tables --> Tables : FlightFareTable "many" --> "1" FlightTable
Tables --> Tables : FlightFareTable "many" --> "1" FareClassTable
Tables --> Tables : SeatTable "many" --> "1" FlightTable
Tables --> Tables : SeatAssignmentTable "1" --> "1" PassengerTable
Tables --> Tables : SeatAssignmentTable "1" --> "1" BookingSegmentTable
Tables --> Tables : SeatAssignmentTable "many" --> "1" SeatTable
Tables --> Tables : PaymentTable "1" --> "1" BookingTable
Tables --> Tables : NotificationTable "many" --> "1" UserTable
Tables --> Tables : ComplaintTable "many" --> "1" UserTable
Tables --> Tables : ComplaintTable "many" --> "1" StaffTable
Tables --> Tables : ChangeRequestTable "many" --> "1" UserTable
Tables --> Tables : ChangeRequestTable "many" --> "1" BookingTable
Tables --> Tables : ChangeRequestTable "many" --> "1" BookingSegmentTable
Tables --> Tables : ChangeRequestTable "many" --> "1" FlightTable
Tables --> Tables : ChangeRequestTable "many" --> "0..1" SeatTable