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

**GET "/register"**: Renders `register.peb` so new users can create an account.

**POST "/register"**: Creates a new user in the database via `AuthService.register(...)`. On success redirects to **/login**; otherwise re-renders `register.peb` with an error.

**GET "/home"**: Checks `UserSession`. If missing, redirects to **/login**. If present, renders `home.peb` with the session object.

**GET "/logout"**: Clears the user session and redirects to **/** (which routes back into the login flow).

