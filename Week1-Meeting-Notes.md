# Sprint 1 – Week 1 Meeting

**Date:** 16 February 2026  
**Time:** 14:00 – 15:30  
**Location:** Library Study Room  
**Attendees:** Weiming Chen, Patrick N. Butuza, Ephraim G. Chen, Dmitrijs Ivanovs  
**Apologies:** None  

---

## 1. Meeting Objectives

- Understand the Flight Booking System specification
- Identify key system components
- Set up GitHub organisation and repository
- Define Sprint 1 Goal
- Allocate initial responsibilities
- Prepare questions for Product Owner meeting
- Agree on Git workflow and collaboration strategy

---

## 2. GitHub Organisation & Repository Setup

During this meeting, we created:

- A GitHub Organisation for the team
- A private repository for the Flight Booking System project
- Enabled Wiki and Projects features
- Set up initial folder structure
- Added all team members as collaborators

We agreed on the following structure:

- `main` branch – stable, production-ready code only
- `feature/*` branches for development
- Pull Requests required before merging
- At least one reviewer required
- No direct commits to `main`

We also created an initial Project Board to track:
- User stories
- Development tasks
- Bugs and improvements

**Action:** All members to familiarise themselves with the repository structure before next meeting.

---

## 3. Specification Discussion Summary

We analysed the three main components:

1. Booking System (Customer-facing)
2. Management System (Staff-facing)
3. User Interaction System (Modifications, cancellations, complaints, notifications)

### Key Observations

- Flight search and booking flow are the core system priorities.
- Validation and security must be considered from the start.
- Accessibility must influence UI design decisions.
- An extension feature will be required to achieve 70%+.

---

## 4. Initial Personas (Draft Discussion)

We agreed to create three primary personas:

- Business Traveller – prioritises speed and efficiency
- Family Traveller – books multiple tickets and values clarity
- Airline Staff Member – manages reservations and reports

**Action:** Draft detailed personas before next meeting.

---

## 5. Sprint Plan Overview

We agreed on a 4-sprint structure:

- Sprint 1: Flight search + database design
- Sprint 2: Full booking flow
- Sprint 3: Management system
- Sprint 4: User interaction + extension + UX refinement

---

## 6. Sprint 1 Goal (Agreed)

> Enable users to search flights by departure, destination, date, and number of passengers and reliably view available results.

### Rationale

- Search is the foundation of the booking system.
- Enables early validation logic testing.
- Provides a stable base for UX refinement.

---

## 7. Technical Considerations (Initial)

- Kotlin backend
- Relational database (to be designed)
- Wireframes before implementation
- Consider test-driven development

---

## 8. Questions for Product Owner

1. Should payment integration be simulated?
2. Is seat selection required?
3. Are loyalty systems expected?
4. Expected scale of system?
5. Any specific security or legal constraints?

---

## 9. Action Items

| Task | Owner | Deadline | Status |
|------|-------|----------|--------|
| Draft personas | A, B | 18 Feb | In Progress |
| Complete repository structure | C | 17 Feb | In Progress |
| Draft database schema | D | 20 Feb | Pending |
| Finalise PO questions | D | 17 Feb | In Progress |
| Create initial wireframes | A | 21 Feb | Pending |

---

## 10. Next Meeting

**Date:** 23 February 2026  
**Focus:**
- Review personas
- Review database design
- Prepare for Product Owner meeting
- Confirm Sprint 1 progress