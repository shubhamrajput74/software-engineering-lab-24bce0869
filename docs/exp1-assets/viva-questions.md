# Experiment 1 — Viva Preparation

**Course:** BCSE301P Software Engineering Lab  
**Student:** Shubham Rajput  
**Project:** Laboratory Equipment Booking and Conflict Management System  

---

## Part A: Official Faculty Viva Questions (Exp 1 Manual, p. 6)

### 1. Why is the waterfall model a poor fit for most web applications today?
Waterfall assumes requirements are completely fixed upfront and delivers working software only at the end of the lifecycle. Modern web applications—like a university lab booking portal—have evolving UI workflows, policy adjustments (e.g., buffer durations, approval rules), and frequent user feedback needs. Because testing and user exposure happen late in Waterfall, misunderstood requirements or usability flaws are expensive to fix.

### 2. How does the V-Model link each development phase to a test level?
The V-Model pairs every left-hand specification/design phase with a corresponding right-hand verification/testing phase:
- **Requirements Analysis** ↔ **Acceptance Testing** (validates that the system meets user needs)
- **System Design** ↔ **System Testing** (validates end-to-end system behavior and non-functional requirements)
- **Architectural / High-Level Design** ↔ **Integration Testing** (verifies interfaces between modules, e.g., Booking Engine ↔ Maintenance Block ↔ Notification Service)
- **Module / Low-Level Design** ↔ **Unit Testing** (verifies individual functions like interval-overlap checks)

### 3. What is the difference between incremental and iterative development?
- **Incremental development** builds and delivers the system in planned slices of functionality (e.g., Increment 1: Equipment Catalog + Basic Booking; Increment 2: Approvals + Maintenance; Increment 3: Notifications + Reports). Each increment adds new features.
- **Iterative development** repeatedly refines and improves the system across cycles, revisiting earlier work based on feedback (e.g., refining the conflict-alert UI and preemption rules over multiple sprints).
- Agile frameworks like **Scrum** combine both: each sprint is iterative (refining the product) and incremental (adding working features).

### 4. Why is risk analysis central to the spiral model?
The Spiral model (Boehm) is explicitly risk-driven: before committing resources to engineering a cycle, the team identifies high-risk technical or requirement uncertainties (e.g., concurrency race conditions in booking, third-party API failures), evaluates alternatives, and builds prototypes or simulations to mitigate those risks. This prevents catastrophic late-stage failures in large or high-risk projects.

### 5. When should a prototype be thrown away rather than evolved?
A **throwaway prototype** should be discarded when it is built solely to clarify unclear UI/UX or requirements using quick, non-production hacks (hardcoded data, no concurrency locks, no security). Evolving such a prototype into production risks carrying forward brittle architecture and security/concurrency bugs (e.g., missing database-level conflict locking). It should only be evolved if built on a clean, modular, tested foundation.

### 6. Name the three Scrum roles, the five events and the three artefacts.
- **Three Roles (Accountabilities):** Product Owner, Scrum Master, Developers (Scrum Team). *(Note: In our solo project, Shubham Rajput fulfills all three accountabilities.)*
- **Five Events:** Sprint (container event), Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective.
- **Three Artefacts (with commitments):** Product Backlog (Product Goal), Sprint Backlog (Sprint Goal), Increment (Definition of Done).

### 7. Which XP practices support quality, and how?
- **Test-Driven Development (TDD):** Writing tests before code ensures high coverage and catches regressions in critical logic like interval-overlap detection.
- **Continuous Integration (CI):** Frequently merging and running automated tests detects integration defects immediately.
- **Pair Programming:** Real-time code review reduces defects and improves design quality.
- **Refactoring:** Continuously improving internal code structure without changing external behavior prevents technical debt.
- **Coding Standards & Simple Design:** Keeps code readable and maintainable.

### 8. Can a team combine two process models? Give an example.
Yes. Industry teams routinely tailor hybrid models. For example, our project uses **Scrum (Tailored for Solo Developer)** as the primary framework, combined with a **Sprint 0 UI Prototype** (from Prototyping) to validate the booking calendar and conflict-warning UX early, and **V-Model-style traceability / UML documentation in the Definition of Done** so Experiments 3–9 remain consistent and auditable.

---

## Part B: Project-Specific Viva Questions

### 9. Why did Tailored Scrum score 4.40 / 5.00 in your decision matrix?
Because our weights emphasize accommodating changing booking/approval policies (20%), early delivery of core booking (20%), campus user feedback (15%), technical risk control (15%), solo feasibility (15%), and documentation (15%). Tailored Scrum scored 5 on changing requirements, early delivery, and feedback, 4 on technical risk (tackling the conflict engine in Sprint 1) and solo fit (using GitHub Projects + sprints without multi-person ceremony bloat), and 3 on documentation (mitigated via DoD). Calculation: `(20×5 + 20×5 + 15×5 + 15×4 + 15×4 + 15×3) / 100 = 440 / 100 = 4.40`.

### 10. How did you adapt Scrum for a single student (team size = 1)?
Traditional Scrum assumes a cross-functional team of 3–9 people. For a solo student, daily stand-ups with teammates are replaced by a **10-minute daily individual progress & blocker check** on the GitHub Projects board; peer code reviews are replaced by **self-review checklists and automated CI checks**; and each BCSE301P experiment is tracked as a sprint on the academic board while software implementation is planned in 2-week sprints.

### 11. What is the primary design challenge of your project, and which user stories address it?
The primary design challenge is **preventing conflicting equipment bookings, including reservations that overlap with scheduled maintenance windows**. It is addressed by `US-06` (atomic rejection of overlapping bookings and cooldown buffers), `US-07` (blocking reservations during scheduled maintenance windows), and `US-12` (preempting/flagging existing bookings and notifying users when urgent maintenance is scheduled).
