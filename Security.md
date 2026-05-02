# Security Testing & Vulnerability Report







# Vulnerability Report: Unauthenticated Page Access
 
## Summary
 
Prior to the introduction of cookie checking, all page routes were accessible without any authentication check. A user could navigate directly to any URL without having a valid cookie token.

 
## Vulnerability
 
Route handlers rendered pages regardless of cookie state. No session validation was performed before responding:
 
```kotlin

private suspend fun handleGetPaymentConfirmation(call: ApplicationCall) {
    val airports = AirportTableAccess().getAll()
 
    call.respond(
        PebbleContent(
            "payment-confirmation.peb",
            mapOf("airports" to airports)
        )
    )
}

```
 
Any user could visit `/payment/profile` (or other sensitive routes) directly in their browser with no cookie, no session, and no booking.
 
**Affected pages included:**
- Payment confirmation
- Seat selection
- Passenger details
- Booking summary
- Staff dashboard
- Staff flight scheduling
- Staff booking
- Complaints pages



## Fix
 
Cookies are now checked to be non-null at the top of every sensitive route handler. If either check fails, the user is redirected:
 
```kotlin

private suspend fun handleGetPaymentConfirmation(call: ApplicationCall) {
    val userSession = AuthService.requireUser(call) ?: return
    val bookingSession = AuthService.requireBooking(call, requireSearch = true) ?: return
 
    // page only renders if both checks pass
    call.respond(
        PebbleContent(
            "payment-confirmation.peb",
            mapOf(
                "userSession" to userSession,
            )
        )
    )
}

```

## New Conventions
 
- Every route handler that serves a sensitive page must begin with the appropriate non-null cookie checks before any other protected logic:
- No sensitive page should ever call `call.respond` or `PebbleContent` before authentication has been confirmed.











## 1. Session Validation
 
### Vulnerability
 
Session authentication was handled inline within each route handler, leading to inconsistent checks across the codebase. The pattern used was:
 
```kotlin

val userSession = call.sessions.get<UserSession>()
val bookingSession = call.sessions.get<BookingSession>()
val userId = userSession?.let { fetchUserId(it) }
 
if (userSession == null || bookingSession == null || userId == null) {
    call.respondRedirect(if (bookingSession == null) "/home" else "/login")
    return
}

```
 
**Issues:**
- `UserSession` cookie without a valid (or null) email address would still pass
- Lots of duplicate code


### Fix
 
Authentication function added to `AuthService`. It validates:
 
1. Existance of `UserSession` cookie
2. Whether session email corresponds to a real user in the database
3. Whether a `BookingSession` exists (when required)
```kotlin

object AuthService {
 
    suspend fun requireUser(call: ApplicationCall): UserSession? {
        val userSession = call.sessions.get<UserSession>()
        val userId = userSession?.let { fetchValidUserId(it.userEmail) }
 
        return if (userSession == null || userId == null) {
            call.respondRedirect("/login")
            null
        } else {
            userSession
        }
    }
 
    suspend fun requireBooking(call: ApplicationCall, requireSearch: Boolean = false): BookingSession? {
        val bookingSession = call.sessions.get<BookingSession>()
        val search = bookingSession?.search
 
        return if (bookingSession == null || (requireSearch && search == null)) {
            call.respondRedirect("/home")
            null
        } else {
            bookingSession
        }
    }
 
    private fun fetchValidUserId(email: String): Int? =
        transaction {
            UserTable
                .select { UserTable.email eq email }
                .singleOrNull()
                ?.get(UserTable.id)
        }
}

```
 
### New Conventions
 
All route handlers that require authentication must use `AuthService` as follows:
 
```kotlin

val userSession = AuthService.requireUser(call) ?: return
val bookingSession = AuthService.requireBooking(call, requireSearch = true) ?: return

```

- `requireUser` must be called on any route that requires a logged-in user
- `requireBooking` must be called on any route that requires an active booking session
- Pass `requireSearch = true` on routes that require flight search data to be present (false by default)
- Never access `call.sessions.get<UserSession>()` directly in route handlers


 
## 2. Session Email Not Validated Against Database
 
### Vulnerability
 
The original session check only verified that a `UserSession` existed in server cookie. It never checked whether the email in the cookie corresponded to a real user in the database.
 
```kotlin

// Before — no DB check, any session cookie passes
if (userSession == null) {
    call.respondRedirect("/login")
    return
}

```
 
### Fix
 
`AuthService.requireUser` now queries the `UserTable` to confirm that the email corresponds to a valid user:

```kotlin

private fun fetchValidUserId(email: String): Int? =
    transaction {
        UserTable
            .select { UserTable.email eq email }
            .singleOrNull()
            ?.get(UserTable.id)
    }

```
 
If the email is not found, the function redirects to the '/login' page.
 
### New Conventions
 
- `singleOrNull` is used over `firstOrNull` because `email` has a `uniqueIndex()` in `UserTable`
 


## 3. Null Safety & NullPointerExceptions
 
### Vulnerability
 
Several instances of unsafe null handling were found that could cause unhandled `NullPointerException` crashes:
 
**a) Incorrect operator precedence producing always-false conditions:**
```kotlin

// Before — requireBooking == null is always false (Boolean cannot be null)
val bookingFailed = bookingSession && requireBooking == null

```
 
**b) Using `!!` on values not guaranteed to be non-null:**
```kotlin

// Before — crashes when requireBooking = false but bookingSession is null
Pair(userSession!!, bookingSession!!)

```
 

### Fix
 
**b)** Explicit `== null` comparison with correct cookie session:
```kotlin

val bookingFailed = requireBooking && (bookingSession == null)
val userFailed = requireUser && (userSession == null || userId == null)

```
 
**c)** Return type changed to reflect what is actually guaranteed - `!!` removed entirely from `AuthService`:
```kotlin

): Pair<UserSession?, BookingSession?>? {
    ...
    return Pair(userSession, bookingSession)
}

```
 
### New Conventions

- `!!` is only acceptable at a call site where you have explicitly defined the value


 
## Validation Testing
 
| Test | Expected Behaviour | Status |
|---|---|---|
| No session cookie present | Redirect to `/login` | Handled by `requireUser` |
| Session cookie with unknown email | Redirect to `/login` | Handled by `fetchValidUserId` DB check |
| Valid user session, no booking session | Redirect to `/home` | Handled by `requireBooking` |
| Valid user and booking session, no search data | Redirect to `/home` when `requireSearch = true` | Handled by `requireBooking(requireSearch = true)` |
| Valid user and booking session with search data | Route proceeds normally | YES |
| `requireSearch = false`, search is null | Route proceeds normally | Booking session returned safely |
 
 
## Security Testing Approach
 
- Manual code review of all route handlers for inline session access
- Trace all paths through `AuthService` for null dereference risks
- Verify redirect targets are correct for each failure case
- Confirm database query uses `singleOrNull` on a unique-indexed column to prevent multiple-result errors