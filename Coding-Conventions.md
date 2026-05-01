# Kotlin TableAccess Conventions

## File and Package Structure
### Package

All TableAccess classes live in the same package so they can be imported from a single location via:

```

package com.flightbooking.access

```

Flat style package access is intentional, and keeps the implementation minimal given the scope of the project. So, do not create sub-packages within the access packages.

### File Naming

File naming should always follow the following structure:

```

{Entity}TableAccess.kt - e.g. AirportTableAccess

```

### Imports

Group imports alphabetically in the following order:

```

1. Project Models
import com.flightbooking.models.Airport
...

2. Project Tables
import com.flightbooking.tables.AirportTable
...

3. Exposed DSL
import org.jetbrains.exposed.sql.SelectAll
...

4. Other libraries (Java Standard Library)
import java.time.Instant
...

```

DO NOT import anything that you will not use.

### Class Structure and Function Order

Functions inside each TableAccess file should adhere to the following structure:

```

1. Read  - all records             - getAll()
2. Read  - primary key             - findById()
3. Read  - by attribute/filter     - getByAttribute(), searchAirports()
4. Read  - compute/derived         - getAirportByOriginCode()
5. Write - create                  - create{Entity}()
6. Write - update                  - updateByAttribute()
7. Write - delete                  - deleteById()

```

Reads should always come before writes, and updates should always come before deletes - helpfully positions all the most used stuff at the top.

### Naming Conventions

```

getAll()         - returns every row List<{Entity}>
findById()       - return {Entity}?
findByX()        - returns filtered row List<{Entity}>
getByAttribute() - returns filtered row List<{Entity}>
searchX()        - returns filtered row List<{Entity}>
createX()        - returns Boolean on DB transaction
updateX()        - returns Boolean on DB transaction
upsertByX()      - return Boolean on DB transaction
deleteById()     - return Boolean on DB transaction   
             
```

It is fine for functions within the class to return NULL values. The caller should always be responsible for dealing with the NULL cases. Empty lists are also to be considered NULL by caller - or processed by function and return NULL instead.

### Transaction Style

Preferred single form expression for transaction based functions, to avoid clutter:

```

// Preferred
fun getAll(): List<Airport> = transaction {
    AirportTable.selectAll().map { it.toAirport() }
}

// Not preferred
fun getAll(): List<Airport> {
    return transaction {
        AirportTable.selectAll().map { it.toAirport() }
    }
}

```

Never nest transactions, this causes awful bugs by Exposed DSL.

### Write Functions

Return Boolean - true on success of transaction, and false otherwise.
Do not write SQLite queries inline, let the DSL handle all queries.
Accept nullable parameters where columns are nullable.

### Comments

Comments should follow KDocs standards outlined at [KDocs - KOTLIN](https://kotlinlang.org/docs/kotlin-doc.html)

Comments should be descriptive.
If adding a comment, seek to write _why_ and not _what_.
DO NOT leave TODOs in the comments.

















***
















# Kotlin Route Conventions

## File and Package Structure

### Package

All route extension functions live in the same package so they can be imported from a single location via:

```

package com.flightbooking.routes

```

Do not create sub-packages inside routes. Keep all route files flat for simplicity.

### File Naming

File naming should always follow the following structure:

```

{Feature}Routes.kt

```

Rules:
- One file per feature
- Auth must always be isolated in `AuthRoutes.kt`
- Never mix multiple features into one file


### Registration in Application.kt

Every route file must be registered inside the central `routing {}` block in the `Application.kt` file.

```

routing {
    authRoutes()
    homeRoutes()
    ...
}

```

## Function Structure

### Extension Function Requirement

Every route file must expose exactly one extension function on `Route`.

```

fun Route.complaintsRoutes() {
    get("/complaints") { ... }
    post("/complaints/submit") { ... }
}

```

DO NOT attach routes to `Application`. All routes should be in their specific feature routes file.

### KDoc Requirement

Every route function must include a KDoc block describing all endpoints.

```

/**

* Complaint routes.
*
* GET  /complaints         — Render complaint form
* POST /complaints/submit  — Submit complaint
* GET  /profile/complaints — View complaint history
  */

```

## Handler Order

Handlers inside a route must follow this structure:

```

1. GET  - list / index
2. GET  - detail / form
3. POST - create / submit
4. POST - update
5. POST - delete

```

## Session and Auth Guards

### Session Check First

Every protected handler must begin with a session check.

```

val userSession = call.sessions.get<UserSession>()
if (userSession == null) {
    call.respondRedirect("/login")
    return@get
}

```

This is essential for security. However, it is often better to use the functions provided by the `Utils.kt` file.


## Parameter Parsing and Validation

### Parse Before Logic

Always parse and validate parameters before performing any database operations.

```

val params = call.receiveParameters()
val message = params["message"].orEmpty().trim()

if (message.length < 2) {
    call.respondRedirect("/complaints?error=missing_fields")
    return@post
}

```


### Preferred Null Handling

```

// Preferred
val value = params["field"].orEmpty().trim()

// Avoid
val value = params["field"] ?: ""

```

### Validation Redirects

- One redirect per failure
- Use short snake_case error keys

```

/complaints?error=missing_fields

```


## Pebble Templates Mapping (Models)

### Explicit Typing

Always declare the map type:

```

mapOf<String, Any>(
    "userSession" to userSession,
    "success"     to "true",
    "error"       to ""
)

```

### Boolean Handling

Pebble treats non-null values as truthy.

```

// Correct
"success" to if (success) "true" else "false"

// Wrong
"success" to success

```


### Standard Keys

```

userSession    - UserSession
bookingSession - BookingSession
success        - "true"/"false"
error          - String
data           - List<T>

```


## Redirect Rules

### Request Pattern

POST handlers should end with a redirect as often as possible.

```

call.respondRedirect("/complaints?success=true")

```


### Redirect Targets

```

Success                    - /page?success=true
Validation failure         - /form?error=key
Auth failure               - /login
Missing booking session    - /home

```


## Database Access

### Use TableAccess Classes

Routes MUST NOT contain raw Exposed transactions where the corresponding functions are available in the TableAccess class. That is what the Kotlin DSL (Exposed) handles.

```

// Preferred
ComplaintTableAccess().findByUserId(user.id)

// NOT Preferred
transaction {
    ComplaintTable.select { ... }
}

```

Complex multi-table operations (e.g. seat selection) may use transactions if justified.


## Comments

### KDoc

Required for:
- Route functions
- Complex handlers

---

### Inline Comments

Use sparingly, explain _why_ and not _what_.

### DONT LEAVE THESE

- TODO comments
- println/debug logs
- redundant comments


## Private Helpers

Helpers and data classes must:

- Be placed at the bottom of the file
- Be marked `private` (otherwise they should be placed in the respective `modelskt` files for global access.

```

private data class SeatLayout(...)

```



















---















# Pebble Template Conventions

## File and Package Structure

### Location

All Pebble templates live in the same directory:

```

src/main/resources/templates/

```

Do not create sub-directories. Keep all templates flat for simplicity.

### File Naming

File naming should always follow the following structure:

```

{feature_name}.peb - home.peb

```

Rules:
- Use `snake_case` for all file names
- One template per page/feature
- Never combine multiple pages into one template

## Document Structure

Every template must follow this structure, in order:

```

1. <!DOCTYPE html>
2. <html lang="en">
3. <head>   — meta, CSS links, title
4. <body>
   a. <nav>
   b. <main>
   c. <footer>
   d. <script> tags

```

### Head

Always include charset and viewport meta tags first, then CSS links, then title.

```html

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <link rel="stylesheet" href="/static/css/Home.css">
  <link rel="stylesheet" href="/static/css/FeatureName.css">

  <title>SkyFlow - Page Title</title>
</head>

```

- Load `Home.css` first - it provides the global base styles including nav, footer, buttons, and typography
- Load feature-specific CSS after
- Title format for main entry pages: `SkyFlow - {Page Name}`

### Nav

Every page should include the standard nav.

```html

<nav>
  <a href="/home" class="brand">
    <div class="brand-badge">✈️</div>
    <span class="brand-title">SkyFlow</span>
  </a>
  <div class="nav-right">
    <a href="#" class="btn-ghost" data-large-font-toggle>Large Font</a>
    <a href="/profile/bookings" class="btn-ghost">My Bookings</a>
    <a href="/profile" class="btn-primary">My Account</a>
  </div>
</nav>

```

- The brand link on the home page should point to `/` instead of `/home`
- The large font button can be removed when deemed suitable

### Main

All page content must be wrapped in `<main>`.

```html

<main>
  <section class="...">
    ...
  </section>
</main>

```

- Use `<section>` elements to divide content areas
- Give each section a descriptive class name matching its purpose

### Footer

Every page should include the standard footer where necessary.

```html

<footer>
  <span>© 2026 SkyBook. All rights reserved</span>
  <div class="footer-links">
    <a href="/privacy">Privacy</a>
    <a href="/terms">Terms</a>
    <a href="/help">Help</a>
    <a href="/complaints">Complaints</a>
  </div>
</footer>

```

### Scripts

Place all `<script>` tags at the bottom of `<body>`, after the footer.

```html

  <script src="/static/javascript/FeatureName.js"></script>
  <script src="/static/javascript/Large_Font.js"></script>
</body>

```

- Inline `<script>` blocks are allowed for small page-specific logic (e.g. toggling UI state)


## Pebble Templating

### Variable Syntax

Use `{{ }}` for outputting variables.

```html

<h1>Welcome, {{ userSession.firstName }}</h1>

```

### Conditionals

Use `{% if %}` for conditional rendering. Always close with `{% endif %}`.

```html

{% if bookingSession.search.tripType == "return" %}
  <span>⇄</span>
{% else %}
  <span>→</span>
{% endif %}

```

### Loops

Use `{% for %}` for iteration. Always close with `{% endfor %}`.

```html

{% for flight in flights %}
  <div>{{ flight.origin }}</div>
{% endfor %}

```

### Standard Model Keys

These keys are passed from routes and should be referenced consistently:

```

userSession    - UserSession object
bookingSession - BookingSession object
success        - "true" / "false" string
error          - error key string e.g. "missing_fields"
data           - List<T>

```

## Forms

### Method and Action

Always declare `method` and `action` explicitly.

```html

<form method="POST" action="/payment" class="payment-form">

```

- Use `GET` for search/filter forms
- Use `POST` for all data submission forms

### Accessibility

All interactive elements must include `aria-label` attributes for accessibility.

```html

<button type="button" aria-label="Decrease adults">-</button>
<input type="text" aria-label="Card number" name="cardNumber" />

```

### Hidden Inputs

Use hidden inputs to carry state that is not directly entered by the user.

```html

<input type="hidden" name="trip_type" id="tripType" value="return" />

```

Always comment hidden inputs to explain why they exist:

```html

<!-- HIDDEN: INPUTS SUBMITTED WITH FORM -->
<input type="hidden" name="adults" id="adultsInput" value="1" />

```

## Comments

Use HTML comments to label major sections. Keep them short and uppercase.

```html

<!-- NAV -->
<!-- HERO -->
<!-- SEARCH CARD -->
<!-- FOOTER -->

```

DO NOT leave TODO comments in templates.

## CSS Classes

Use the shared utility classes from `Home.css` wherever possible:

```

btn-primary     - primary action button
btn-ghost       - secondary/outline button
brand           - nav brand link
field           - form field wrapper
field-inner     - input container with border/background
field-group     - grouped fields inside a card

```

Only introduce new classes in a feature-specific CSS file. Never add inline styles except for minor one-off adjustments that do not warrant a new class.