# Week 5 Meeting

**Date:** 18 March 2026  
**Time:** 11:00 - 11:30  
**Location:** EC Stoner IT Cluster  
**Attendees:** Weiming Chen, Patrick N. Butuza, Ephraim G. Chen, Dima Ivanovs

---

## 1. Meeting Objectives

- Review progress on the user-side flow pages agreed last week
- Confirm the remaining pages needed to complete the end-to-end booking journey
- Align on the new Change Request workflow requirement and staff visibility needs
- Plan continued work on testing and documentation for existing routes/pages
- Allocate ownership for the next set of deliverables

---

## 2. Progress Review & Key Decisions

### User-Side Flow Progress
We reviewed the current state of the user-facing pages and confirmed the project is moving toward a complete end-to-end journey (search → booking → payment → account management).

### Change Request Workflow Confirmed
We confirmed that booking amendments should not be directly editable by users on the My Bookings page.  
Instead, changes should be submitted as a **Change Request** that can be reviewed and processed on the staff side.

As part of this decision, we agreed the system needs:
- A **User Change Request page** (submitted from My Bookings)
- A **Staff Notifications page** to display and manage submitted requests (status updates + deletion where appropriate)

---

## 3. Next Pages to Build (Agreed)

We agreed the next sprint focus is completing the remaining core pages required by the wireframes and user flow:

- **Payment page** (complete booking and payment confirmation flow)
- **Passenger Details page** (collect passenger information for a booking)
- **Change Request page** (user submits requested flight/seat changes for approval)
- **Staff Notifications page** (staff manage change requests)

These pages are treated as the remaining blockers for a complete end-to-end demonstration.

---

## 4. Engineering Quality Work (Tests + Documentation)

We agreed to continue improving overall code quality alongside page work:
- Add/expand **tests** for key routes and flows
- Add **documentation comments** to existing code (routes, models, and any major logic sections)

---

## 5. Task Allocation (Agreed)

We reaffirmed that:
- Work should be split so each member owns at least one deliverable
- Page implementation work is coordinated with the database logic and route testing
- Documentation should follow the established style so future changes remain maintainable

---

## 6. Next Meeting

**Date:** 25 March 2026  

**Focus:**
- Review progress on Payment + Passenger Details pages
- Demo the Change Request submission flow and Staff Notifications handling
- Check that tests and documentation additions are landing cleanly alongside feature work