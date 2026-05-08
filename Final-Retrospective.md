# Final Retrospective

## Project Duration

27 March - 8 May

## Project Goal

Complete the flight booking system by extending the core search and booking workflow into a more complete product, including seat selection, loyalty points, booking management, staff tools, complaints and inquiries, accessibility improvements, and stronger testing and documentation traceability.

## What Went Well

- The team completed the main passenger journey from searching for flights through booking, payment, seat selection, and confirmation.
- Seat selection became much more complete, including return flight handling, session storage, fare class colours, and clearer confirmation page information.
- Passenger-facing booking management improved through better booking cards, cancellation support, booking ordering, airport search fixes, and more detailed booking information.
- Loyalty points were added and refined, including demo-user points, point transactions, and payment confirmation display.
- Staff functionality became much broader, including staff dashboards, flight management, fare class management, booking management, notifications, complaints, and inquiries.
- Accessibility and UI consistency improved across the project through screen reader support, large font support, accessibility self-checks, shared navigation/footer refactoring, and visual polish.
- Testing improved significantly near the end of the project, with expanded route tests, shared fixtures, database setup fixes, KDoc comments, detekt fixes, and clearer traceability labels on pull requests.
- Pull requests were much more consistently labelled by feature area and user story, making it easier to show how the final product connects to the requirements.

## What Could Have Gone Better

- Some testing and documentation work was still concentrated near the end, which made the final stage busier than expected.
- Seat selection, payment, fare classes, and confirmation had more dependencies on session and database state than expected.
- Some UI consistency and accessibility issues were easier to notice after features were already implemented.
- A few fixes, such as price calculation, booking saving, route security, and demo-data setup, were discovered late during integration.
- More regular end-to-end checks earlier in the final phase would have reduced last-minute integration fixes.

## What We Learned

- Full booking systems need continuous integration testing because small changes in one route can affect later pages.
- Feature labels and user-story labels are very useful once the project has many pull requests.
- Accessibility should be checked throughout development, not only during final polish.
- Staff pages and passenger pages need consistent layout patterns so that the application feels like one system.
- Demo data is important for testing and presenting features reliably.
- KDocs, route tests, and code quality checks make the project easier to maintain when many features are being merged quickly.

## Action Items

| Action | Owner | Status |
|---|---|---|
| Complete pull request labels and user story traceability | Weiming | Completed |
| Complete route, integration, and shared fixture test coverage | Dima | Completed |
| Complete final booking, payment, seat selection, and confirmation checks | Patrick | Completed |
| Complete demo data and final documentation updates | Ephraim | Completed |
| Complete accessibility and UI consistency review | Weiming | Completed |
| Complete staff pages, fare class, bookings, complaints, and inquiries polish | Patrick | Completed |
| Complete code quality checks, KDocs, detekt fixes, and test documentation | Dima | Completed |
| Complete loyalty points and demo-user data checks | Ephraim | Completed |

## Final Project Outcome

The final stage completed the flight booking system as a connected end-to-end application rather than a set of separate pages.

The project now supports the main customer flow, including flight search, booking, payment, seat selection, confirmation, booking management, loyalty points, complaints, and change requests. It also includes staff-facing tools for managing flights, bookings, fare classes, notifications, complaints, and inquiries.

The team also completed the actions carried forward from Sprint 2. Testing, documentation, pull request labels, accessibility checks, and end-to-end flow checks were all improved before the final submission. The main improvement from the final stage was that the team became better at connecting implementation work to user stories, tests, and visible product quality.
