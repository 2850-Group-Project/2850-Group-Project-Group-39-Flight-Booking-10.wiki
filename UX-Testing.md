# UI Evaluation Report
 
## Overview: END-TO-END EXPERIENCE
 
A user interface and usability test was conducted to evaluate the end-to-end flight booking experience. The test focused on three commonly performed user tasks: booking a flight, reviewing a booking, and cancelling a booking. Findings were used to directly inform improvements to the interface.


## Test Setup

### Tasks

Participants were asked to complete the following tasks in order:

1. Book a one-way flight for 2 passengers from London to New York on 12 August 2026
2. Check that the booking had been recorded
3. Cancel their most recent booking


### Pre-Test Conditions

Before the session began, the following was confirmed with the participant:

- Consent was obtained for participation in the test
- The participant was made aware that they may request the removal of their data at any time by contacting [zfxf6456@leeds.ac.uk](mailto:zfxf6456@leeds.ac.uk)
- All three tasks were explained and understood
- The participant confirmed that they possessed no impairments that might affect their ability to complete the tasks

### Practical Setup

- The participant began the session already logged in
- The user profile contained pre-existing bookings to simulate a realistic account state


## Results

### Task 1: Booking a One-Way Flight

**Outcome: Completed successfully**

<img alt="Screenshot 2026-05-04 123607" src="https://github.com/user-attachments/assets/64d112b4-a4f0-4d67-b35d-d970deacbff7" />

The participant moved through most of the booking flow without difficulty:

- **Flight search**: The autocomplete for origin and destination was found to be intuitive and required no assistance
- **Flight selection**: Identifying the correct flight by date was straightforward
- **Passenger details**: Entering passenger information presented no issues
- **Payment**: Entering card details and applying a points discount was described as intuitive; the participant specifically noted that the prominently displayed total price was a helpful detail
- **Confirmation**: The booking confirmation page was found to be clear and informative

**Issue identified: Seat selection:**

The participant encountered confusion during seat selection. After selecting seats (which were visually highlighted to confirm selection), the participant attempted to click a different seat expecting it to reassign. Repeated clicks produced no result, leading to visible confusion.

The participant asked aloud: *"How do I reset the seats?"*

Without assistance, the participant spent approximately 5 seconds scrolling the page before locating the **Reset All Seats** button at the top. Once found, they reset their selection and completed the task without further difficulty.

<img alt="Screenshot 2026-05-04 123808" src="https://github.com/user-attachments/assets/9eb61724-54b8-40d3-8db5-8e089ec8ed87" />


### Task 2: Check the Booking

**Outcome: Completed successfully**

<img alt="Screenshot 2026-05-04 124033" src="https://github.com/user-attachments/assets/65adc90e-f404-4a2d-a52a-79eb4c39183e" />

The participant navigated to their bookings without hesitation, clicking the **My Bookings** button directly from the booking confirmation page (demonstrating that the button placement was effective).

Upon reaching the bookings page, the participant appeared lost before reading the booking status in detail and confirming that the booking was present and confirmed.



### Task 3: Cancel the Most Recent Booking

**Outcome: Completed successfully**

<img alt="Screenshot 2026-05-04 124441" src="https://github.com/user-attachments/assets/99c77f7a-7997-4efb-b771-0e19f9670dee" />

The participant completed the cancellation flow with only a single incident:

- The cancel button was located and clicked quickly
- The participant paused to read the confirmation prompt before proceeding (suggesting the confirmation step was appropriately visible and not intrusive)
- Upon cancellation, the participant responded positively to the booking remaining visible on the page with a **Cancelled** status, rather than being removed entirely

**Issue identified: Booking Cancellation Display:**

The participant appeared confused when the booking was cancelled. It appeared as though the double booking had not been cancelled properly, since only 1 single cancellation appeared at the top of the page.


## Changes Implemented

Based on the findings above, the following changes were made to the interface.


### 1. Seat Selection: Sticky Assignment Panel

**Issue:** The participant had to scroll back to the top of the page to locate the Reset All Seats button, causing confusion and interrupting the flow of the task.

**Change:** The seat assignment panel has been made sticky, so that it remains visible at the top of the viewport as the user scrolls. This ensures that seat selections and reset controls are always accessible regardless of scroll position.

<img alt="Screenshot 2026-05-04 130318" src="https://github.com/user-attachments/assets/20187fcd-b09f-4e78-a195-132290b11a17" />

<img alt="Screenshot 2026-05-04 130334" src="https://github.com/user-attachments/assets/3c4b6319-afc2-4012-86f7-42f7d4d2b263" />

**Impact:** Users no longer need to scroll to verify or reset their seat selection, reducing friction and eliminating the confusion observed during testing.



### 2. My Bookings: Improved Booking Card Layout

**Issue:** The participant appeared momentarily uncertain when first viewing the bookings page. The booking reference number was displayed as the primary heading of each card, which is not immediately meaningful to a user scanning for their trip.

**Change:** Booking cards have been updated so that the **origin → destination route** is displayed as the card title, with the booking reference demoted to a secondary detail. This makes it significantly faster for users to identify the booking they are looking for at a glance.

<img alt="Screenshot 2026-05-04 131407" src="https://github.com/user-attachments/assets/0f943c27-dc6e-43ec-b782-ace7fa7b119f" />

**Impact:** Users can immediately identify their bookings by route rather than having to cross-reference a reference number, reducing cognitive load and the momentary confusion observed during testing.


### 3. My Bookings: Improved Cancellation Layout

**Issue:** The participant clicked to cancel the booking which appeared to only return a single row that was cancelled from the booking (i.e, only 1 passenger was cancelled).

**Change:** Booking cards that have been cancelled have been updated such that they display both of the booking segments to be cancelled on the booking. Perhaps it would be beneficial if the system also included some way to selectively cancelled booking segments from bookings, rather than cancelling the whole booking.


<img alt="Screenshot 2026-05-04 134833" src="https://github.com/user-attachments/assets/9b4aced2-75df-42ef-95b0-48cde98b2224" />
<img alt="Screenshot 2026-05-04 134850" src="https://github.com/user-attachments/assets/7a8ec5f3-4293-4e52-ad33-9fb7dc1282e2" />


## Summary

| Area | Issue | Severity | Status |
|---|---|---|---|
| Seat selection | Reset button required scrolling to find | Medium | FIXED: panel is now sticky |
| My Bookings | Booking reference used as card title | Low | FIXED: route now used as title |
| My Bookings | Booking cancellation displays all rows | Medium | FIXED: cancellations remove all passengers from that card |

Overall the usability test demonstrated that the core booking flow is intuitive and well-received. The 3 issues identified were both minor, localised, and have been FIXED.




<br><br><br><br><br><br>




## Overview: SUBMITTING-COMPLAINTS

A user interface and usability test was conducted to evaluate the support experience. The test focused on a commonly performed user task: seeking support after a booking issue. Findings were used to directly inform improvements to the interface.


## Test Setup

### Tasks

Participants were asked to complete the following task:

1. Seek support from the website after receiving a booking confirmation but experiencing an issue


### Pre-Test Conditions

Before the session began, the following was confirmed with the participant:

- Consent was obtained for participation in the test
- The participant was made aware that they may request the removal of their data at any time by contacting [zfxf6456@leeds.ac.uk](mailto:zfxf6456@leeds.ac.uk)
- The task was explained and understood
- The participant confirmed that they possessed no impairments that might affect their ability to complete the task

### Practical Setup

- The participant began the session already logged in
- The user profile contained pre-existing bookings to simulate a realistic account state


## Results

### Task 1: Seek Support

**Outcome: Completed successfully**

The participant was able to submit a message to contact staff without assistance.

<img alt="Screenshot 2026-05-04 144346" src="https://github.com/user-attachments/assets/57a925dd-23a1-45f4-aecc-c46a3c1673dc" />
<img alt="Screenshot 2026-05-04 144357" src="https://github.com/user-attachments/assets/1b09beb1-fac1-4d0e-a268-e56f1ed6ba62" />


**Issue identified: Terminology (“Complaints”)**

The participant expressed dissatisfaction with the use of the term **Complaints** for the support section. They stated that the wording felt inappropriate, as they were not making a complaint but simply seeking help with an issue.


## Changes Implemented

Based on the findings above, the following changes were made to the interface.


### 1. Support Page: Terminology Update

**Issue:** The term **Complaints** made the participant feel uncomfortable when attempting to seek help.

**Change:** The **Complaints** page has been renamed to **Help**.

**Impact:** The updated terminology better reflects user intent and creates a more approachable experience when seeking help.

<img alt="Screenshot 2026-05-04 150848" src="https://github.com/user-attachments/assets/b517a4b1-2b3e-46df-b29d-c038634a9d06" />



### 2. Footer: Terminology Update

**Issue:** The footer also used the term **Complaints**, reinforcing the same issue.

**Change:** All instances of **Complaints** in the footer have been renamed to **Help**.

**Impact:** Consistent terminology across the interface improves clarity and user comfort when navigating to support options.

<img alt="Screenshot 2026-05-04 150814" src="https://github.com/user-attachments/assets/4b91935f-a9f4-4145-b76a-9b3eaa820569" />

## Summary

| Area | Issue | Severity | Status |
|---|---|---|---|
| Support page | Use of “Complaints” terminology | Low | FIXED: renamed to “Help” |
| Footer | Use of “Complaints” terminology | Low | FIXED: renamed to “Help” |

Overall the usability test demonstrated that the support flow is functional and intuitive. The terminology issue identified was minor and has been fixed across the support page and footer.

## UX and Accessibility Validation Summary

This section summarises how usability findings, persona needs, and accessibility checks influenced the final interface. The aim was not only to make the system functional, but to make common booking and staff workflows clear, readable, and usable for different types of users.

### Design Change Traceability

| Evidence Source | Persona / User Need | Issue Found | Design Change Made | Outcome |
|---|---|---|---|---|
| End-to-end booking UX test | Teacher Traveller, First-Time Flyer | Seat reset controls were not visible once the user scrolled down the seat map. | Made the seat assignment panel sticky so selected seats and reset controls remain visible. | Reduced confusion during seat selection and made group seat assignment easier to manage. |
| End-to-end booking UX test | Business Traveller, Last-Minute Booker | My Bookings cards used booking reference as the main title, which was not meaningful when scanning quickly. | Changed booking cards to use the route as the primary title and moved the booking reference into secondary details. | Users can identify bookings faster without cross-checking reference numbers. |
| End-to-end booking UX test | First-Time Flyer | Cancelled bookings were not visually clear enough when multiple passengers or segments were involved. | Updated cancelled booking cards so the cancelled state is shown clearly across the relevant booking details. | Reduced uncertainty after cancellation and made the booking state easier to understand. |
| Support flow UX test | First-Time Flyer | The word “Complaints” felt too formal and negative for users seeking help. | Renamed customer-facing wording from “Complaints” to “Help” where appropriate. | The support route feels more approachable and better matches the user’s intent. |
| Support flow UX test | First-Time Flyer | Footer wording repeated the same terminology issue. | Updated footer wording to match the Help/support terminology. | Improved consistency across navigation and support entry points. |

### Accessibility Validation

Accessibility was checked through a manual review of key passenger and staff journeys, supported by static inspection of templates and interface controls. The checks focused on issues likely to affect users completing the main booking and support tasks.

| Area Checked | What Was Checked | Evidence / Implementation | Result |
|---|---|---|---|
| Form labels and accessible names | Inputs, selects, buttons, repeated controls, and generated passenger fields were checked for visible labels or `aria-label` values. | Passenger details, payment, staff bookings, staff flights, staff notifications, and seat selection controls include contextual labels. | Passed manual/static review. |
| Keyboard access | Core controls such as flight selection, seat selection, booking filters, modal actions, and staff form controls were checked for keyboard reachability. | Buttons and form controls use native interactive elements where possible; disabled placeholder links are removed from tab order using `tabindex="-1"`. | Passed manual review for main journeys. |
| Focus visibility | Inputs and important controls were checked for visible focus styling. | CSS includes focus states across user and staff forms, including booking, payment, registration, staff pages, and change request pages. | Passed manual review. |
| Screen-reader support | Dynamic states such as selected seats, selected flights, point redemption, errors, and status messages were checked for ARIA support. | Seat buttons use dynamic `aria-label` and `aria-pressed`; live regions are used for seat assignment, character count, payment total, and status/error messages. | Passed manual/static review. |
| Large text support | Readability support was checked across shared passenger and staff pages. | The Large Font toggle stores the preference in `localStorage` and updates toggle `aria-pressed` / `aria-label` state. | Implemented. |
| Modal behaviour | Destructive booking and staff actions were checked for clearer confirmation and accessible dialog structure. | Cancellation/delete modals use dialog roles, labels, descriptions, and focus handling where implemented. | Implemented for key destructive actions. |
| Error and status messages | Error feedback and status updates were checked for visibility and screen-reader announcement where relevant. | Several templates use `role="alert"`, `role="status"`, or `aria-live="polite"` for validation and state changes. | Implemented in key flows. |

### Remaining Accessibility Limitations

The accessibility review focused on the main assessed user journeys rather than a full formal WCAG audit. Automated tools such as axe or WAVE were not used across every page, so there may still be minor contrast, heading-order, or ARIA issues outside the main booking, profile, support, and staff workflows.

However, the final interface includes deliberate accessibility improvements across the core journeys: readable controls, contextual labels, visible focus states, keyboard-friendly interactions, large-font support, and clearer status feedback.