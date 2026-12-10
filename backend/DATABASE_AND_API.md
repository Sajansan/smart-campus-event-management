# Database & Backend Architecture Overview

**Contributor:** A. R. Akisayan (Database & Backend)  
**Stack:** Node.js, Express REST API, MySQL (Aiven), Sequelize ORM, JWT, bcrypt

---

## Core Database Entities

* **Users & Roles:** Stores student and staff credentials (hashed via `bcrypt`) with strict role mapping (`Student`, `Event Organizer`, `Department Coordinator`, `System Administrator`) and account suspension/restoration flags.
* **Events & Proposals:** Tracks event lifecycle states (`Draft` → `Pending Review` → `Approved/Published` or `Returned/Rejected` with review notes), venue assignments, schedules, and seat capacities.
* **Registrations & Attendance:** Links eligible students to published events, enforces unique registration constraints, tracks 48-hour cancellation rules, and records organizer check-in status.
* **Feedback:** Stores post-event student ratings and comments tied to verified attendance.

---

## Key Backend Integrity & Security Rules

1. **Role-Based Access Control (RBAC):** JWT authentication middleware protects all private API routes and enforces role permissions (e.g., organizers can only edit their own drafts and check in participants for their own events).
2. **Venue Conflict Prevention:** Blocks coordinators from approving overlapping events scheduled at the same venue and time window.
3. **Concurrent Seat Allocation:** Uses database-level transactional locking to ensure atomic seat decrements, guaranteeing at most 1 successful booking under concurrent requests for the final remaining seat.
