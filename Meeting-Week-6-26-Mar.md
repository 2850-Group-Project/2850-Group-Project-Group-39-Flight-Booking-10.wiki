# Week 6 Meeting

**Date:** 26 March 2026  
**Time:** 12:00 - 1:00  
**Location:** EC Stoner IT Cluster  
**Attendees:** Patrick N. Butuza, Ephraim G. Chen, Dima Ivanovs

---

## 1. Meeting Objectives

- Review progress on Payment, Passenger Details, Change Request, and Staff Notifications pages
- Address any technical issues encountered
- Discuss remaining tasks
- Align on plans over Easter break

---

## 2. Progress Review & Key Decisions

### User-Side Flow Progress
We reviewed progress on the pages agreed last sprint.

Passenger Details, Change Request, Staff Notifications pages completed

There was a bug where the payment page couldn't get the current booking session
- Solution: add a new table to the database to store the booking session's cookie information instead

Another issue was jvm running out of memory because flight search was returning all flights at once
- Solution: task allocated to group member to investigate and resolve issue

Extension tasks
We discussed extension tasks and agreed to defer them until the main booking process is complete and tested

---

## 3. Next Pages to Build (Agreed)
- Decided that a confirmation page after the payment page was needed, to confirm the payment was processed and that the booking sequence was completed

---

## 4. Engineering Quality Work (Tests + Documentation)
- We agreed that we could start fixing detekt and ktlint issues now that most pages were complete
- Alongside continuing to add/expand tests for key routes and flows

---

## 5. Tasks Allocation
- Reminder to complete large Check-in before deadline
- Fix issue with getting cookie data
- Begin resolving detekt and ktlint errors
- Continue adding tests for key routes and flows

## 6. Next Meeting

After Easter

**Focus:**
- Review progress on Payment + fixing getting booking session cookie data
- Review progress achieved over Easter, and remaining tasks