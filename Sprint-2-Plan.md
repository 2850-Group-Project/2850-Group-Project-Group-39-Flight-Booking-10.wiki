# Sprint 2 Plan

## Sprint Duration
3 March – 16 March

## Sprint Goal

> Allow users to complete a full booking process including selecting a flight, entering passenger details, and confirming payment (simulated).

---

## Rationale

- Builds on Sprint 1 search functionality.
- Delivers core system value: booking flights.
- Enables early end-to-end testing.

---

## User Stories Included

- US5: Select a flight
- US6: Enter passenger details
- US7: Simulate payment process
- US8: View booking confirmation

---

## Technical Tasks

- Create Reservation entity
- Implement booking workflow
- Implement passenger data validation
- Implement simulated payment logic
- Store reservations in database
- Write integration tests

---

## Testing Strategy

- Unit tests for booking logic
- Integration tests for full booking flow
- Validation tests for email and passenger inputs
- Edge case testing (duplicate booking, invalid payment)

---

## Risks

- Complex data relationships
- Poor input validation
- Booking duplication issues

---

## Definition of Done

- Full booking process works end-to-end
- Reservation stored correctly in database
- Integration tests passing
- Error handling prevents system crashes
- Documentation updated