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

All route extension functions live in the same package so they can be imported and registered consistently:

```

package com.flightbooking.routes

```

Do not create sub-packages inside `routes`. Keep all route files flat for simplicity and discoverability.

### File Naming

File naming should always follow the following structure:

```

{Feature}Routes.kt

```

Examples:

```

ComplaintsRoutes.kt
BookingRoutes.kt
AuthRoutes.kt

```

Rules:
- One file per feature
- Auth must always be isolated in `AuthRoutes.kt`
- Never mix multiple features into one file

---

### Registration in Application.kt

Every route file must be registered inside the central `routing {}` block.

The order matters — more specific routes should come before broader ones.

```

routing {
authRoutes()
homeRoutes()
flightRoutes()
bookingRoutes()
seatSelectionRoutes()
paymentRoutes()
complaintsRoutes()
profileRoutes()
}

```

---

## Function Structure

### Extension Function Requirement

Every route file must expose exactly one extension function on `Route`.

```

fun Route.complaintsRoutes() {
get("/complaints") { ... }
post("/complaints/submit") { ... }
}

```

Do NOT attach routes to `Application`.

```

❌ WRONG
fun Application.complaintsRoutes() { ... }

```

---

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

A developer should understand the full surface area of the file without opening handlers.

---

## Handler Order

Handlers inside a route must follow this structure:

```

1. GET  - list / index
2. GET  - detail / form
3. POST - create / submit
4. POST - update
5. POST - delete

```

Example:

```

GET  /profile/complaints
GET  /complaints
POST /complaints/submit
POST /profile/bookings/change
POST /profile/bookings/cancel

```

Related routes should remain adjacent.

---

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

Nothing should execute before this — no parsing, no DB calls.

---

### User Lookup

If a full user object is required:

```

val user = UserTableAccess().findByEmail(userSession.userEmail)
if (user == null) {
call.respondRedirect("/login")
return@get
}

```

---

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

---

### Preferred Null Handling

```

✅ Preferred
val value = params["field"].orEmpty().trim()

❌ Avoid
val value = params["field"] ?: ""

```

---

### Validation Redirects

- One redirect per failure
- Use short snake_case error keys

```

/complaints?error=missing_fields

```

Avoid human-readable messages in URLs.

---

## Template Model (Pebble)

### Explicit Typing

Always declare the map type:

```

mapOf<String, Any>(
"userSession" to userSession,
"success"     to "true",
"error"       to ""
)

```

---

### Boolean Handling

Pebble treats non-null values as truthy.

```

✅ Correct
"success" to if (success) "true" else "false"

❌ Wrong
"success" to success

```

---

### Standard Keys

```

userSession - UserSession
success     - "true"/"false"
error       - String
data        - List<T>

```

---

## Redirect Rules

### PRG Pattern (MANDATORY)

All POST handlers must end with a redirect.

```

call.respondRedirect("/complaints?success=true")

```

Never render directly after POST.

---

### Redirect Targets

```

Success            → /page?success=true
Validation failure → /form?error=key
Auth failure       → /login
Missing session    → source page

```

---

## Database Access

### Use TableAccess Classes

Routes must not contain raw Exposed transactions.

```

✅ Correct
ComplaintTableAccess().findByUserId(user.id)

❌ Wrong
transaction {
ComplaintTable.select { ... }
}

```

---

### Exception Rule

Complex multi-table operations (e.g. seat selection) may use transactions if justified.

Document why clearly in comments.

---

## Comments

### KDoc

Required for:
- Route functions
- Complex handlers

---

### Inline Comments

Use sparingly:

```

✅ Explain WHY
❌ Do not explain WHAT

```

Bad:

```

// check session

```

Good:

```

// Pebble treats Boolean as truthy — convert to string

```

---

### Prohibited

- TODO comments
- println/debug logs
- redundant comments

---

## Private Helpers

Helpers and data classes must:

- Be placed at the bottom of the file
- Be marked `private`

```

private data class SeatLayout(...)

```

---

## Full Template

```

package com.flightbooking.routes

import io.ktor.server.routing.*
import io.ktor.server.application.*
import io.ktor.server.request.*
import io.ktor.server.response.*
import io.ktor.server.pebble.*
import io.ktor.server.sessions.*
import com.flightbooking.models.UserSession

/**

* <Feature> routes.
*
* GET  /<path>        — description
* POST /<path>/submit — description
  */
  fun Route.<feature>Routes() {

  get("/<path>") {
  val userSession = call.sessions.get<UserSession>()
  if (userSession == null) {
  call.respondRedirect("/login")
  return@get
  }

  ```
   val success = call.request.queryParameters["success"] == "true"
   val error   = call.request.queryParameters["error"].orEmpty()

   call.respond(PebbleContent("<template>.peb", mapOf<String, Any>(
       "userSession" to userSession,
       "success"     to if (success) "true" else "false",
       "error"       to error
   )))
  ```

  }

  post("/<path>/submit") {
  val userSession = call.sessions.get<UserSession>()
  if (userSession == null) {
  call.respondRedirect("/login")
  return@post
  }

  ```
   val params = call.receiveParameters()
   val field  = params["field"].orEmpty().trim()

   if (field.isBlank()) {
       call.respondRedirect("/<path>?error=missing_fields")
       return@post
   }

   val user = UserTableAccess().findByEmail(userSession.userEmail)
   if (user == null) {
       call.respondRedirect("/login")
       return@post
   }

   XTableAccess().createX(user.id, field)

   call.respondRedirect("/<path>?success=true")
  ```

  }
  }

```

---

## Pre-PR Checklist

Before opening a PR, verify:

- File is in `com.flightbooking.routes`
- Uses `Route` extension function
- KDoc lists all routes
- Handlers follow correct order
- Session check is first line in every handler
- Parameters parsed before DB calls
- Error keys use snake_case
- POST uses redirect (PRG)
- Template map is `mapOf<String, Any>`
- Booleans passed as strings
- No raw transactions (unless justified)
- No debug output
- No unused imports
- Private helpers are at bottom
