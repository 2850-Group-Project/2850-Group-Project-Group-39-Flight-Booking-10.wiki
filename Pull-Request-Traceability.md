```md
# Pull Request and User Story Traceability

This page documents how our user stories are linked to pull requests.

## Traceability Method

User stories are maintained in the project Wiki and each story has a stable ID, such as `US1`, `US2`, or `US17`.

Pull requests are linked to user stories using GitHub labels in this format:

```text
story:US<number>-<short-name>
```

For example:

```text
story:US1-search-flights
story:US10-seat-selection
story:US17-accessibility
story:US20-tests-docs-traceability
```

A pull request can have more than one `story:*` label if it contributes to multiple user stories.

## Label Types

We use two levels of labels:

| Label Type | Purpose | Example |
|---|---|---|
| User story label | Directly links a PR to a user story | `story:US10-seat-selection` |
| Area label | Groups PRs by feature area | `booking-flow` |
| Quality label | Tracks tests, CI, documentation, and code quality work | `testing-ci-docs` |

The `story:*` labels are the main evidence for linking pull requests to user stories.

## User Story Label Mapping

| User Story | Story Label | Supporting Area Label | Linked Pull Requests |
|---|---|---|---|
| US1 - Search Flights | `story:US1-search-flights` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS1-search-flights%22) |
| US2 - Validate Search Inputs | `story:US2-validate-search-inputs` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS2-validate-search-inputs%22) |
| US3 - Select Flight | `story:US3-select-flight` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS3-select-flight%22) |
| US4 - Enter Passenger Details | `story:US4-passenger-details` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS4-passenger-details%22) |
| US5 - Simulated Payment | `story:US5-payment` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS5-payment%22) |
| US6 - View Booking | `story:US6-view-booking` | `passenger-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS6-view-booking%22) |
| US7 - Modify or Cancel Booking | `story:US7-modify-cancel-booking` | `passenger-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS7-modify-cancel-booking%22) |
| US8 - View Loyalty Points | `story:US8-loyalty-points` | `passenger-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS8-loyalty-points%22) |
| US9 - User Registration and Login | `story:US9-auth` | `security-routing` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS9-auth%22) |
| US10 - Select Seats | `story:US10-seat-selection` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS10-seat-selection%22) |
| US11 - Booking Confirmation | `story:US11-confirmation` | `booking-flow` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS11-confirmation%22) |
| US12 - Submit and Track Complaints | `story:US12-complaints` | `complaints-support` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS12-complaints%22) |
| US13 - Staff Authentication | `story:US13-staff-auth` | `staff-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS13-staff-auth%22) |
| US14 - Manage Flights | `story:US14-manage-flights` | `staff-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS14-manage-flights%22) |
| US15 - Manage Bookings | `story:US15-manage-bookings` | `staff-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS15-manage-bookings%22) |
| US16 - Respond to Customer Inquiries | `story:US16-inquiries` | `complaints-support` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS16-inquiries%22) |
| US17 - Accessibility Support | `story:US17-accessibility` | `accessibility-ui` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS17-accessibility%22) |
| US18 - Staff Notifications | `story:US18-staff-notifications` | `staff-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS18-staff-notifications%22) |
| US19 - Booking Change Requests | `story:US19-change-requests` | `passenger-pages` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS19-change-requests%22) |
| US20 - Tests and Documentation Traceability | `story:US20-tests-docs-traceability` | `testing-ci-docs` | [View PRs](https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS20-tests-docs-traceability%22) |

## How to Find Linked Pull Requests

To view pull requests linked to a story, filter closed PRs by the story label.

Example for US17:

```text
is:pr is:closed label:"story:US17-accessibility"
```

Example GitHub URL:

```text
https://github.com/2850-Group-Project/2850-Group-Project/pulls?q=is%3Apr+is%3Aclosed+label%3A%22story%3AUS17-accessibility%22
```

## Updating Pull Request Labels

When a pull request implements or supports a user story, add the relevant `story:*` label.

Example:

```bash
gh pr edit 113 \
  --repo "2850-Group-Project/2850-Group-Project" \
  --add-label "story:US17-accessibility"
```

If a pull request supports multiple stories:

```bash
gh pr edit 113 \
  --repo "2850-Group-Project/2850-Group-Project" \
  --add-label "story:US17-accessibility,story:US20-tests-docs-traceability"
```

## Engineering Quality Evidence

Engineering quality work is tracked using:

```text
testing-ci-docs
story:US20-tests-docs-traceability
```

This links tests, CI, documentation, detekt, ktlint, and traceability work to a dedicated user story.

This satisfies the requirement that our testing and documentation work is connected to user stories and pull requests.
```