# Project Specification — Single Source of Truth

> **Status:** Provisional working specification (based on Project 10 from the faculty project list) — *Prepared for student review*.  
> **Note:** Faculty approval and batch-level uniqueness have not been independently verified in this workspace.

## 1. Project Identification

- **Project Title:** Laboratory Equipment Booking and Conflict Management System
- **Source Reference:** Project 10 — *Laboratory Equipment Booking* (BCSE301P Exp 1 Manual, p. 2)
- **Project Type:** Individual / Solo Project (Team Size: 1)
- **Student:** Shubham Rajput

### Role Assignment (Solo Student)

All functional responsibilities are undertaken by **Shubham Rajput** (not separate team members):

| Functional Role | Assigned Person | Scope of Responsibility |
|---|---|---|
| Product Owner | Shubham Rajput | Maintains requirements, product backlog, and scope consistency across Experiments 1–10 |
| Architect | Shubham Rajput | Leads system modelling (WBS, ERD, DFD, UML, architecture) |
| Quality Lead | Shubham Rajput | Performs consistency reviews, 100%-rule checks, and testing verification |
| Scrum Master | Shubham Rajput | Manages sprint/experiment tracking, board workflow, and schedule |
| Repository Owner | Shubham Rajput | Administers Git branches, commits, pull requests, and assessment tags |
| Developer | Shubham Rajput | Implements core modules and automation scripts |
| Tester | Shubham Rajput | Designs and executes test cases and validation checks |
| DevOps and Deployment | Shubham Rajput | Manages CI workflows, environment configuration, and deployment |
| Documentation Lead | Shubham Rajput | Prepares lab records, viva preparation, and submission packages |

---

## 2. Problem Statement & Proposed Solution

### Problem Statement
University research laboratories house shared, high-value instruments (e.g., spectrometers, oscilloscopes, 3D printers, centrifuges) used by students and researchers across departments. Manual logbooks or ad-hoc spreadsheets frequently cause double-bookings, unrecorded cancellations, unscheduled downtime surprises during preventive/corrective maintenance, and lack of usage accountability.

### Proposed Solution
A web-based **Laboratory Equipment Booking and Conflict Management System** that centralizes equipment availability, enforces atomic conflict detection against existing reservations and scheduled maintenance blocks, routes bookings through lab in-charge approval where required, tracks actual check-in/check-out usage, and dispatches automated notifications.

### Concise Project Description (For Report)
The **Laboratory Equipment Booking and Conflict Management System** is a web-based platform designed for university laboratories to manage shared scientific and engineering instruments. Researchers and students can browse equipment availability, submit time-slot reservations, and track usage; laboratory in-charges review and approve bookings while enforcing safety prerequisites; maintenance technicians schedule preventive and corrective maintenance windows; and administrators manage equipment inventories and role-based access. By integrating an atomic conflict-detection engine with an external email/notification service, the system prevents overlapping reservations and blocks bookings during scheduled maintenance windows, eliminating double-bookings and improving instrument utilization.

---

## 3. Actors & External Systems

| ID | Actor / External System | Type | Responsibilities in System |
|---|---|---|---|
| `ACT-01` | **Researcher / Student** | Primary Human Actor | Searches equipment, checks real-time availability, creates/modifies/cancels reservations, checks in/out for usage, views notifications |
| `ACT-02` | **Laboratory In-charge** | Primary Human Actor | Approves/rejects booking requests, configures approval rules & safety prerequisites, logs usage/condition, escalates conflicts |
| `ACT-03` | **Administrator** | Primary Human Actor | Manages equipment catalog, lab rooms, user accounts/roles, booking policies, and utilization reports |
| `ACT-04` | **Maintenance Technician** | Primary Human Actor | Schedules maintenance blocks, updates equipment operational status (`Available`, `Under Maintenance`, `Out of Service`), records repair/calibration logs |
| `EXT-01` | **Email / Notification Service** | External System | Delivers asynchronous email and in-app notifications for confirmations, approvals, rejections, reminders, and maintenance-conflict alerts |

---

## 4. Functional Scope (In-Scope Modules)

1. **M1 — Equipment Catalog & Inventory Management:** Add, edit, categorize, and decommission instruments; define lab location, safety prerequisite flags, and operational status.
2. **M2 — Reservation & Conflict Detection Engine:** Real-time slot availability search, atomic interval overlap detection (`[start_time, end_time)`), cooldown/buffer enforcement, booking creation, modification, and cancellation.
3. **M3 — Approval & Usage Tracking:** Lab in-charge approval/rejection queue, check-in/check-out timestamps, no-show handling, and post-use condition notes.
4. **M4 — Maintenance Block Management:** Creation and management of preventive/corrective maintenance windows; automatic conflict detection that blocks new bookings and flags/cancels overlapping existing bookings with notification.
5. **M5 — Notifications & Alerts:** Event-driven dispatch via external Email/Notification Service (`EXT-01`) for booking lifecycle events, upcoming slot reminders, and maintenance preemption alerts.
6. **M6 — User Access & Administration:** Role-based access control (`ACT-01` to `ACT-04`), policy configuration (max booking duration, advance window), and equipment utilization reporting.

### Out-of-Scope Features
- Online payment processing or financial billing for equipment usage
- Direct IoT hardware interlock / smart-plug power control
- Equipment procurement, vendor invoicing, and purchase-order management
- Federated multi-institution Single Sign-On (SSO)

---

## 5. Non-Functional Expectations & Design Challenge

- **Primary Design Challenge:** **Preventing conflicting equipment bookings, including reservations that overlap with scheduled maintenance windows.** This requires strict interval-overlap validation (`existing.start < new.end AND existing.end > new.start`), transactional/atomic booking commits to prevent race conditions, and deterministic precedence rules when an urgent maintenance block is scheduled over an existing tentative/approved reservation.
- **Non-Functional Expectations:**
  - *Consistency & Integrity:* Zero double-bookings under concurrent requests.
  - *Usability:* Clear calendar/timeline view of available vs. booked vs. maintenance slots.
  - *Auditability:* Immutable log of booking state transitions, approvals, and maintenance actions.
  - *Performance:* Availability queries and conflict checks under 1 second for typical lab loads.
  - *Security:* Role-based access control; researchers cannot approve their own bookings or modify maintenance blocks.

---

## 6. Technical Assumptions & Solo-Development Constraints

- **Target Stack (for future implementation & COCOMO sizing):** Python/FastAPI or Node.js/Express backend with PostgreSQL (relational database supporting range/exclusion constraints) and a modern web frontend (React/TypeScript or HTML/CSS/JS).
- **Solo-Development Constraints:**
  - Single developer handles all analysis, modelling, coding, testing, and documentation sequentially.
  - No parallel sub-teams; schedule must be resource-leveled to 100% of one student's capacity.
  - Reviews are self-reviews supplemented by automated validation scripts and checklist verification (documented as a solo-project deviation from multi-person peer review).
