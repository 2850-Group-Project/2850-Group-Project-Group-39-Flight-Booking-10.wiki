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

