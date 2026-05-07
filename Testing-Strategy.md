# Testing Strategy

This page documents our testing strategy for the Flight Booking System.

The aim of our testing strategy is to make sure the main user journeys, staff journeys, routing behaviour, database interactions, and engineering quality checks are covered before final submission.

## Testing Goals

Our testing goals are:

- Verify that important user-facing routes work correctly.
- Verify that staff-facing routes are protected and behave correctly.
- Check that booking flow pages can be reached in the correct order.
- Check that invalid inputs are rejected or redirected safely.
- Check that database-backed workflows use isolated test data.
- Support engineering quality through CI, ktlint, detekt, and documentation.

## Test Types

### Route Tests

Route tests check that Ktor routes respond correctly.

They are used for:

- Login and registration routes.
- Passenger pages.
- Flight search routes.
- Booking routes.
- Seat selection routes.
- Payment routes.
- Confirmation routes.
- Complaint routes.
- Staff dashboard, staff flights, staff bookings, and staff notifications.

These tests help confirm that each page or endpoint returns the expected status code, redirect, or content.

### Flow Tests

Flow tests check that multi-step journeys work across several pages or actions.

Important flows include:

- Register or log in.
- Search for flights.
- Select a flight.
- Enter passenger details.
- Select seats.
- Complete payment.
- View confirmation.
- View or manage bookings.
- Submit complaints and view responses.
- Staff login and management workflows.

Flow tests are important because a single route may work by itself, but the full user journey can still fail if session data or redirects are wrong.

### Database Integration Tests

The application uses SQLite and Exposed for database access.

Tests should not write to the main local database. Instead, integration tests use temporary SQLite database files so test runs do not change real development data.

This protects:

- Existing bookings.
- User accounts.
- Staff accounts.
- Flight and airport data.
- Seat assignments.
- Loyalty point records.

### Validation Tests

Validation tests check that invalid or incomplete input is handled safely.

Examples include:

- Missing login details.
- Invalid registration input.
- Missing flight selection.
- Invalid passenger details.
- Invalid payment data.
- Invalid staff form data.
- Attempts to access protected pages without login.

### Engineering Quality Checks

In addition to functional tests, we use code quality checks.

The main checks are:

```bash
./gradlew test
./gradlew ktlintCheck
./gradlew detekt
```

These checks support consistent formatting, maintainability, and safer code.

## Test Environment

The project uses:

- Kotlin
- Ktor test host
- JUnit 5
- SQLite temporary databases for integration tests
- GitHub Actions for CI quality checks

The test support code creates temporary database files so tests can run independently from the main application database.

## Test Coverage by User Story

| User Story | Main Area Tested | Example Test Focus |
|---|---|---|
| US1 - Search Flights | Flight search | Search page loads and matching flights are shown |
| US2 - Validate Search Inputs | Validation | Missing or invalid search values are rejected |
| US3 - Select Flight | Booking flow | Selected flight and fare are stored in session |
| US4 - Enter Passenger Details | Passenger details | Passenger form accepts valid passenger data |
| US5 - Simulated Payment | Payment | Payment page creates payment and redirects to confirmation |
| US6 - View Booking | Profile bookings | User can view their own bookings |
| US7 - Modify or Cancel Booking | Booking management | Booking cancellation updates booking status |
| US8 - View Loyalty Points | Profile and points | Points balance and transactions are displayed |
| US9 - User Registration and Login | Authentication | User register/login/logout routes work |
| US10 - Select Seats | Seat selection | Available seats can be selected and unavailable seats are blocked |
| US11 - Booking Confirmation | Confirmation | Confirmation page displays booking summary |
| US12 - Submit and Track Complaints | Complaints | User can submit complaints and view responses |
| US13 - Staff Authentication | Staff auth | Staff login/register routes work |
| US14 - Manage Flights | Staff flights | Staff can create, update, and delete flights |
| US15 - Manage Bookings | Staff bookings | Staff can create and update bookings |
| US16 - Respond to Customer Inquiries | Staff inquiries | Staff can respond to complaints |
| US17 - Accessibility Support | UI/accessibility | Large font, readable pages, labels, and navigation support |
| US18 - Staff Notifications | Staff notifications | Staff can view, update, and delete notifications |
| US19 - Booking Change Requests | Change requests | User can submit booking change requests |
| US20 - Tests and Documentation Traceability | Quality work | Tests, CI, documentation, and PR labels are linked |

## Pull Request Traceability

Pull requests are linked to user stories using GitHub labels in the format:

```text
story:US<number>-<short-name>
```

For example:

```text
story:US10-seat-selection
story:US17-accessibility
story:US20-tests-docs-traceability
```

This means testing work can be traced back to both:

- The user story it supports.
- The pull request where it was implemented or verified.

More detail is documented in:

[Pull Request Traceability](Pull-Request-Traceability)

## Continuous Integration

The project uses GitHub Actions for quality checks.

The CI workflow runs:

```bash
./gradlew ktlintCheck
./gradlew detekt
./gradlew test
run: npm run a11y:axe
```

These checks help ensure that code merged into `main` follows formatting and maintainability rules.

## Definition of Done for Tested Work

A feature or fix should be considered done when:

- The relevant route or flow has been tested.
- Important invalid input cases are handled.
- The test uses isolated data where database state is involved.
- The PR has the correct user story label.
- The PR has the correct area label, such as `booking-flow`, `staff-pages`, or `testing-ci-docs`.
- Existing tests and quality checks pass.