# Smart Campus Event Management System

A centralized, responsive web application developed by **Group 66** (The Open University of Sri Lanka — **EER4189**) for **Don Bosco Info Tech (DBIT)**.

---

## Project Overview

Campus event announcements were previously scattered across informal channels and noticeboards, while manual registrations and proposal approvals created heavy administrative overhead. This platform provides a single digital home for campus events with structured proposal approval, venue conflict prevention, role-based access control, and attendance check-in.

### System Roles & Features
* **Student:** Create an account, browse/search/filter published events, register for eligible events, view personal registrations, cancel registrations, and submit event feedback.
* **Event Organizer:** Create and edit draft event proposals, submit proposals for departmental approval, and check in registered participants at events.
* **Department Coordinator:** Review departmental event proposals, approve/reject/return proposals with feedback reasons, and prevent overlapping venue bookings.
* **System Administrator:** Manage staff invitations, assign user roles, suspend or restore accounts, and oversee all campus events and registration lists.

---

## System Architecture & Deployment

* **Frontend:** React + TypeScript + Vite (Deployed on **Vercel**)
* **Backend REST API:** Node.js + Express + JWT + bcrypt (Deployed on **Railway**)
* **Database:** MySQL + Sequelize ORM (Hosted on **Aiven**)

---

## Project Team (Group 66)

* **S. Sajansan** — Team Lead, Frontend, Integration, Jira & GitHub
* **A. R. Akisayan** — Database & Backend
* **C. Paulraj** — UI/UX Design (Figma)
* **K. A. S. Ashen** — Frontend Support

---

## Quality & Non-Functional Targets

* **Security:** 100% of unauthorized access attempts denied on protected API routes using JWT and role-based middleware.
* **Data Integrity:** Atomic seat allocation ensuring only 1 successful registration under 20 concurrent requests for a single remaining seat.
* **Performance & Responsiveness:** Responsive layout across mobile (`360px`) and desktop (`1366px`) viewports, targeting <3s event list response times and 99% monthly uptime.

---

## Local Setup

### 1. Backend
```powershell
cd backend
npm ci
Copy-Item .env.example .env
npm run dev
```
Configure `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, and `JWT_SECRET` in `backend/.env` before starting. Run `npm run db:check` to verify MySQL connectivity.

### 2. Frontend
```powershell
cd frontend/smart-campus-hub
npm ci
npm run dev
```

### 3. Validation
```powershell
npm --prefix backend run check
npm --prefix frontend/smart-campus-hub run lint
npm --prefix frontend/smart-campus-hub run build
```

