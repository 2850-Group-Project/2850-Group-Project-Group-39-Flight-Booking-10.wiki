# Sprint 2 Retrospective

## Sprint Duration

3 March - 26 March

## Sprint Goal

Allow users to complete a full booking process including selecting a flight, entering passenger details, and confirming payment using a simulated payment flow.

## What Went Well

- The booking workflow became more complete and connected to the search functionality from Sprint 1.
- The team worked on the main end-to-end booking journey: select flight, enter passenger details, simulate payment, and view confirmation.
- Passenger validation became more important and helped improve the reliability of the booking process.
- Database work expanded from flight search into reservation and booking-related data.
- The sprint made it easier to see how route tests and integration tests should be organised.
- The booking flow gave the team a clearer understanding of future features such as seat selection, loyalty points, and booking management.

## What Could Have Gone Better

- The booking flow had more complex data relationships than expected.
- Some validation and edge cases were harder to handle once multiple pages were connected.
- Testing full flows took longer than testing individual routes.
- Documentation for pull request traceability was still incomplete.
- Some pull requests were grouped by feature area, but not all were linked directly to user stories at the time.

## What We Learned

- Multi-step workflows need integration tests, not just unit tests.
- Session data and database state are important when testing booking flows.
- Passenger details, payment, and confirmation depend on each other, so changes in one step can affect the whole journey.
- Clear acceptance criteria make it easier to decide whether a booking feature is complete.
- Pull request labels help show which user stories were implemented by which pieces of work.

## Action Items

| Action | Owner | Status |
|---|---|---|
| Improve booking flow validation | Patrick | Completed |
| Add integration tests for the booking process | Dima | In progress |
| Document how user stories link to pull requests | Weiming | In progress |
| Add labels to pull requests for feature areas and user stories | Ephraim | In progress |
| Continue improving testing strategy documentation | Dima | In progress |
| Use end-to-end flow checks before merging booking-related changes | Patrick | Ongoing |

## Sprint 2 Outcome

Sprint 2 delivered the core booking workflow and helped the team identify the importance of testing complete user journeys.

The main improvement identified was that testing and documentation should be planned alongside implementation. This makes it easier to prove that each user story has been implemented, tested, and linked to the correct pull requests.
