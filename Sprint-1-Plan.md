# Sprint 1 Plan

## Sprint Duration
17 February – 2 March

## Sprint Goal

> Enable users to search for flights by departure airport, destination airport, travel date, and number of passengers, and display available results reliably.

---

## Rationale

- Flight search is the foundation of the booking system.
- Enables early database design and validation logic.
- Provides a base for future booking flow.
- Allows early UX testing and iteration.

---

## User Stories Included

- US1: Search for flights
- US2: Validate search inputs
- US3: Display available flight results
- US4: Handle no results scenario

---

## Technical Tasks

- Design database schema (Flight entity)
- Implement search logic
- Implement input validation
- Create basic UI for search page
- Write unit tests for search functionality

---

## Testing Strategy

- Unit tests for search filtering logic
- Boundary tests (invalid dates, empty fields)
- Error handling tests
- Manual UX review session at end of sprint

---

## Risks

- Incorrect database modelling
- Poor validation leading to crashes
- Scope creep into booking flow

---

## Definition of Done

- Search functionality works without crashes
- Validation prevents invalid inputs
- At least 80% unit test coverage for search logic
- Pull requests reviewed and merged
- Updated documentation in Wiki