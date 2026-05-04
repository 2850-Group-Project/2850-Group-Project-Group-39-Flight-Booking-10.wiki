┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                          PRESENTATION / ROUTING                                          |
│                                       authRoutes   staffAuthRoutes   pagesRoutes  staffPagesRoutes                       │ 
│                                        flightSelectRoutes   airportSearchRoutes   bookingRoutes                          │
│                                        seatSelectionRoutes   paymentRoutes   confirmationRoutes                          │
│                                       complaintsRoutes   changeRequestRoutes   staffBookingsRoutes                       │
│                                                          staffNotificationsRoutes                                        │
└──────────────────────────────┬─────────────────────────────────────────────────────────────────────┬─────────────────────┘
                               |                                                                     |
                               | calls                                                               | or calls
                               |                                                                     |
                               V                                                                     V
┌─────────────────────────────────────────────────────┐           ┌───────────────────────────────────────────────────────────────────┐
│              SERVICE / BUSINESS LOGIC               │   uses    |                            TABLE ACCESS                           |
│   AuthService   StaffAuthService   PointsService    │──────────>|      AirportTableAccess   FlightTableAccess   UserTableAccess     |
│   AirportImportService   FlightImportService        │           |    BookingTableAccess   PassengerTableAccess   SeatTableAccess    |
└─────────────────────────────────────────────────────┘           |    PaymentTableAccess   StaffTableAccess   ComplaintTableAccess   |
                                                                  |          NotificationTableAccess  ChangeRequestTableAccess        |
                                                                  |        BookingSegmentTableAccess   SeatAssignmentTableAccess      |
                                                                  | FareClassTableAccess   FlightFareTableAccess   PointsTableAccess  |
                                                                  └──────────────────────────────────┬────────────────────────────────┘
                                                                                                     |
                                                                                                     | queries via Exposed
                                                                                                     |
                                                                                                     V
                                                                  ┌─────────────────────────────────────────────────────────────────┐
                                                                  │                          DATABASE TABLES                        │
                                                                  │   AirportTable   FlightTable   FareClassTable   FlightFareTable │
                                                                  │      UserTable   BookingTable   PaymentTable   PassengerTable   │
                                                                  │       BookingSegmentTable   SeatTable   SeatAssignmentTable     │
                                                                  │          StaffTable   ComplaintTable   NotificationTable        │
                                                                  │   ChangeRequestTable   UserPointsTable   PointsTransactionTable │
                                                                  └─────────────────────────────────┬───────────────────────────────┘
                                                                                                    |
                                                                                                    | maps to table models
                                                                                                    |
                                                                                                    V
                                                                  ┌─────────────────────────────────────────────────────────────────┐
                                                                  │                           DOMAIN MODELS                         │
                                                                  │         User   Airport   Flight   FlightFare   FareClass        │
                                                                  │          Booking   BookingSegment   Passenger   Payment         │
                                                                  │     Seat   SeatAssignment   Staff   Complaint   Notification    │
                                                                  │          ChangeRequest   UserPoints   PointsTransaction         │
                                                                  │   FlightWithFares   FareOption   PassengerInput   FlightSearch  │
                                                                  │            UserSession   StaffSession   BookingSession          │
                                                                  └─────────────────────────────────────────────────────────────────┘


┌───────────────────────────────────────────────────────────────────┐
│                  EXTERNAL FLIGHT DATA APIS                        │
│                        AviationStackClient                        │
│   ApiAirport · ApiFlight · AirportApiResponse · FlightApiResponse │
│    Pagination · ApiFlightEndpoint · ApiFlightInfo · ApiAircraft   │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
                                 | used by
                                 V
            AirportImportService   FlightImportService

┌─────────────────────────────────────────────────────────────────┐
│                    GENERAL INFRASTRUCTURE                       │
│    ROUTING --> ACCESS LOGIC --> EXPOSED + MODELS --> DATABASE   │
└─────────────────────────────────────────────────────────────────┘

From | To | Mechanism
-- | -- | --
Routes | Services | Direct function calls
Routes | Access classes | Direct function calls (where no service abstraction exists)
Services | Access classes | Direct function calls
Access classes | Tables | Exposed ORM transaction { } blocks
Tables | Models | ResultRow.toModel() mapper functions
Routes | Session models | Ktor session cookies (call.sessions.get/set)
Import services | AviationStackClient | HTTP API calls
Application | DBFactory | initialiseDatabase() at startup
DBFactory | All Tables | SchemaUtils.create(...)


<hr>
<h2>3. Key Relationship Summary</h2>
<pre><code>Application
  └─ registers ──► all route modules
  └─ calls ──────► DBFactory.init()

DBFactory
  └─ creates ────► all *Table objects

Route modules
  └─ call ───────► AuthService / StaffAuthService
  └─ call ───────► PointsService (payment routes)
  └─ call ───────► *TableAccess classes (directly for data retrieval)
  └─ read/write ─► UserSession / StaffSession / BookingSession (cookies)

AuthService
  └─ uses ───────► UserTableAccess, PasswordUtil

StaffAuthService
  └─ uses ───────► StaffTableAccess, PasswordUtil

PointsService
  └─ uses ───────► PointsTableAccess

AirportImportService / FlightImportService
  └─ uses ───────► AviationStackClient
  └─ writes via ─► AirportTableAccess / FlightTableAccess

*TableAccess
  └─ queries ────► corresponding *Table (via Exposed ORM)
  └─ maps to ────► domain model data classes

FlightTableAccess
  └─ joins across ► FlightTable + FlightFareTable + FareClassTable + AirportTable
  └─ returns ────► List&lt;FlightWithFares&gt;
</code></pre></body></html><!--EndFragment-->
</body>
</html>