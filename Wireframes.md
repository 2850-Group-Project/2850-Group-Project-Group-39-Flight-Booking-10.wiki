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

