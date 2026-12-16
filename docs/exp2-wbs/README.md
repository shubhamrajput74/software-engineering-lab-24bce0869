# Experiment 2: Work Breakdown Structure and Estimation

| Field | Details |
|---|---|
| **Experiment Number** | 2 of 10 |
| **Experiment Title** | Work Breakdown Structure and Estimation |
| **Lab Manual Date** | 16 December 2026 *(printed in faculty manual)* |
| **Actual Execution Date** | 16 December 2026 *(prepared for student review)* |
| **Course** | BCSE301P — Software Engineering Lab |
| **Faculty** | Prof. Anil Kumar K, SCOPE, VIT Vellore |
| **Student** | Shubham Rajput |
| **Project Mode** | Individual / Solo Project (Team Size: 1) |
| **Repository** | `https://github.com/shubhamrajput74/software-engineering-lab-24bce0869` *(remote configured; push pending auth)* |
| **Git Tag** | `exp2-final` *(pending student review before tagging)* |

---

## 1. Aim

To decompose the **Laboratory Equipment Booking and Conflict Management System** into a Work Breakdown Structure (WBS) in four views — **product-based, process-based, geographic-based, and role-based** — satisfying the 100% rule; to estimate effort, duration, staffing, and cost using **Basic COCOMO (organic mode)** and **three-point PERT**; and to build a resource-leveled schedule with dependencies, milestones, critical path, and baseline in **ProjectLibre**.

---

## 2. Tools Used

| Tool | Purpose | Version / Status |
|---|---|---|
| **draw.io Desktop** | Native `.drawio` WBS trees and high-resolution PNG/PDF exports | `v32.8.8` (macOS ARM64) |
| **Microsoft Excel** / `openpyxl` | WBS dictionary (`wbs-dictionary.xlsx`), 100%-rule cross-reference (`wbs-cross-reference.xlsx`), COCOMO & PERT workbook (`cocomo-pert.xlsx`) | Microsoft Excel / `openpyxl 3.1.5` |
| **ProjectLibre** | Native `.pod` schedule, Gantt chart, resource sheet, network diagram, critical path, baseline | `ProjectLibre 1.9.8` |
| **Git & GitHub CLI (`gh`)** | Version control, branches, tagging | `git 2.15.0`, `gh 2.102.0` |

---

## 3. Brief Theory

A **Work Breakdown Structure (WBS)** is a deliverable-oriented hierarchical decomposition of the total project scope into manageable **work packages** (typically 8–80 hours each) with a single accountable owner. The **100% rule** mandates that the sum of child elements at every level equals 100% of the parent scope—neither omitting required work nor adding out-of-scope work.

**Basic COCOMO (Organic Mode)** provides a macro-level, top-down estimate for small teams on familiar problems using estimated thousands of lines of code ($\text{KLOC}$):

$$E = 2.4 \times (\text{KLOC})^{1.05} \text{ person-months}, \quad D = 2.5 \times E^{0.38} \text{ months}, \quad \text{Staff} = \frac{E}{D}$$

**Three-Point PERT Estimation** provides a micro-level, bottom-up task estimate using Optimistic ($O$), Most Likely ($M$), and Pessimistic ($P$) durations:

$$T_e = \frac{O + 4M + P}{6}, \quad \sigma = \frac{P - O}{6}, \quad \text{Variance} = \sigma^2$$

---

## 4. The Four WBS Classifications

1. **Product-Based WBS (`wbs-product.drawio`):** Organizes the 18 work packages under 6 system deliverables (`1 Equipment Catalog & Inventory`, `2 Reservation & Conflict Engine`, `3 Approval & Usage Tracking`, `4 Maintenance Block Management`, `5 Notifications, Access & Reporting`, `6 Project Mgmt, Design, QA & Deploy`).
2. **Process-Based WBS (`wbs-process.drawio`):** Reorganizes the exact same 18 work packages by SDLC phase (`1 Project Management`, `2 Requirements`, `3 Design`, `4 Implementation`, `5 Testing`, `6 Deployment`).
3. **Geographic-Based WBS (`wbs-geographic.drawio`):** Uses a **clearly documented hypothetical planning classification** (`1 Vellore`: planning, design & core dev; `2 Chennai`: testing, integration, UAT & deployment). *Disclosure: Shubham Rajput is a solo student; this classification does not represent two physical teams.*
4. **Role-Based WBS (`wbs-role.drawio`):** Reorganizes the same 18 work packages by functional responsibility (`1 Product Owner`, `2 Architect`, `3 Developer`, `4 Quality Lead`, `5 Scrum Master`, `6 DevOps`), all performed by **Shubham Rajput**.

---

## 5. Procedure Followed

1. Derived **18 canonical work packages (`WP-01`–`WP-18`)** from Experiment 1's 16 user stories (`US-01`–`US-16`), ensuring every work package falls within 16.0–50.7 hours (inside the 8–80 hour guideline).
2. Built all four 3-level WBS diagrams in draw.io (`wbs-*.drawio`) and exported high-resolution PNG and PDF files in `diagrams/`.
3. Documented all 18 work packages in [wbs-dictionary.xlsx](wbs-dictionary.xlsx) and programmatically verified the 100% rule in [wbs-cross-reference.xlsx](wbs-cross-reference.xlsx).
4. Estimated system size (**5.60 KLOC** across 6 modules + core) and computed Basic COCOMO and Three-Point PERT in [cocomo-pert.xlsx](cocomo-pert.xlsx).
5. Imported the WBS, PERT durations, finish-to-start dependencies, 5 zero-duration milestones, and single resource (`Shubham Rajput`) into ProjectLibre (`1.9.8`) to produce the schedule.

---

## 6. WBS Diagrams (Four Views)

![Figure 1: Product-Based WBS](diagrams/wbs-product.png)
*Figure 1: Three-level Product-Based WBS (`wbs-product.drawio`) covering all 18 canonical work packages across 6 deliverable branches.*

![Figure 2: Process-Based WBS](diagrams/wbs-process.png)
*Figure 2: Three-level Process-Based WBS (`wbs-process.drawio`) organizing the same 18 work packages across 6 SDLC phases.*

![Figure 3: Geographic-Based WBS](diagrams/wbs-geographic.png)
*Figure 3: Three-level Geographic-Based WBS (`wbs-geographic.drawio`) using hypothetical Vellore/Chennai planning classification for solo student Shubham Rajput.*

![Figure 4: Role-Based WBS](diagrams/wbs-role.png)
*Figure 4: Three-level Role-Based WBS (`wbs-role.drawio`) mapping functional responsibilities—all executed by Shubham Rajput.*

---

## 7. WBS Dictionary & 100% Rule Verification

All 18 work packages are documented in [wbs-dictionary.xlsx](wbs-dictionary.xlsx) with ID, outline number, title, description, deliverable, owner (`Shubham Rajput`), functional role, measurable acceptance criteria, dependencies, effort (days & hours), and related backlog stories.

Cross-view consistency and the **100% rule** are verified in [wbs-cross-reference.xlsx](wbs-cross-reference.xlsx) (`100% Rule Verification` sheet):
- **CHK-01 to CHK-04:** Exactly **18** work packages in Product, Process, Geographic, and Role views — **PASS**.
- **CHK-05:** Single unique actual owner (`Shubham Rajput`) across all 18 work packages — **PASS**.
- **CHK-06:** All 18 work packages fall within 8–80 hours (min: 16.0 hrs, max: 50.7 hrs) — **PASS**.
- **CHK-07:** Total effort is identical across all four views (**66.67 days = 533.33 hours**) — **PASS**.

---

## 8. Basic COCOMO Estimation (Organic Mode)

*(System size is an **estimated** 5,600 LOC = **5.60 KLOC**, not measured source code.)*

| Module | Expected Technology | Est. LOC | Rationale |
|---|---|---:|---|
| M1: Equipment Catalog & Inventory | Python/FastAPI + React/TS + PostgreSQL | 850 | CRUD endpoints, schema, search/filter UI |
| M2: Reservation & Atomic Conflict Engine | PostgreSQL Exclusion/Locks + Python + UI | 1,350 | Calendar timeline, interval-overlap & cooldown logic |
| M3: Approval Workflow & Usage Tracking | Python/FastAPI + React/TS | 800 | Approval queue, check-in/out & condition audit log |
| M4: Maintenance Block & Preemption | Python/FastAPI + React/TS | 950 | Maintenance scheduling, status control, preemption cascade |
| M5: External Notification Adapter | Python Async Worker + SMTP/Webhook | 550 | Event dispatcher, retry queue, email templates |
| M6: RBAC & Utilization Analytics | JWT/RBAC Middleware + Reporting UI | 700 | 4-role guards, date-range utilization reports |
| CORE: Config, Migrations & Test Harness | Alembic + Pytest | 400 | Bootstrap, migrations, concurrency test fixtures |
| **Total** | — | **5,600 (5.60 KLOC)** | — |

### COCOMO Calculations (Organic Mode)

- **Effort ($E$):** $2.4 \times 5.60^{1.05} = \mathbf{14.65\text{ person-months}}$
- **Nominal Duration ($D$):** $2.5 \times 14.65^{0.38} = \mathbf{6.93\text{ months}}$
- **Average Staffing ($\text{Staff}$):** $14.65 / 6.93 = \mathbf{2.11\text{ FTE persons}}$
- **Solo-Equivalent Duration (Team Size = 1):** $14.65 / 1 = \mathbf{14.65\text{ months}}$
- **Theoretical Labor Cost (at ₹60,000 / person-month):** $14.65 \times 60,000 = \mathbf{₹8,78,941.40}$ *(theoretical project labor benchmark, not actual student expenditure)*

*COCOMO vs. Solo Schedule:* The nominal staffing formula yields 2.11 full-time people; we do not alter COCOMO constants to force Staff = 1. Instead, we note that with one student (Team Size = 1), the resource-constrained calendar duration expands accordingly.

---

## 9. Three-Point PERT Estimation

All 18 work packages are calculated in [cocomo-pert.xlsx](cocomo-pert.xlsx) (`PERT Estimation` sheet).

### Worked PERT Example (`WP-05`: Atomic Conflict & Cooldown Engine)
- $O = 4\text{ days}$, $M = 6\text{ days}$, $P = 10\text{ days}$
- $T_e = \frac{4 + 4(6) + 10}{6} = \frac{38}{6} = \mathbf{6.33\text{ days}}$ (**50.7 hours** at 8 hrs/day)
- $\sigma = \frac{10 - 4}{6} = \mathbf{1.00\text{ day}}$, $\text{Variance} = \sigma^2 = \mathbf{1.00}$

### Portfolio PERT Summary
- **Total Expected Effort:** $\sum T_e = \mathbf{66.67\text{ person-days}}$ (**533.33 hours** $\approx \mathbf{3.33\text{ person-months}}$ at 160 hours/person-month (20 days × 8 hrs))
- **Portfolio Standard Deviation:** $\sigma_{\text{total}} = \sqrt{\sum \sigma_i^2} = \mathbf{2.03 (critical path; portfolio 2.42)\text{ days}}$
- **PERT-Equivalent Theoretical Cost (at ₹60,000/month):** $3.33 \times 60,000 = \mathbf{₹2,00,000.00}$
- **COCOMO vs. PERT Reconciliation:** Top-down COCOMO (14.65 PM) models full commercial/institutional lifecycle overhead for 5.60 KLOC, whereas bottom-up PERT (3.33 PM) sums focused solo MVP work packages.

---

## 10. ProjectLibre Schedule, Critical Path & Resource Leveling

- **Configuration:** Planned start `2027-01-04`, Standard calendar (8 hrs/day, 5 days/week), single human resource `Shubham Rajput` (100% Max Units).
- **Milestones (0-day duration):** `MS-1` Requirements & Design Baseline; `MS-2` Sprint 1 Review; `MS-3` Sprint 2 Review; `MS-4` Sprint 3 Review; `MS-5` Final Project Release & Sign-off.
- **Dependency-Based Critical Path:** `WP-13 → WP-14 → WP-15 → WP-01 → WP-03 → WP-04 → WP-05 → WP-09 → WP-16 → WP-17 → WP-18` (44.00 days if parallel branches ran simultaneously).
- **Solo-Resource Leveling:** Because `Shubham Rajput` cannot work >100% on parallel branches (`WP-02`, `WP-03`, `WP-08`, `WP-11`), leveling sequences parallel tasks to keep daily utilization $\le 100\%$, resulting in a solo-leveled duration of **~67 working days (~3.05 months)**.

---


### Critical Path Schedule Table (Forward & Backward Pass)
*(Computed in working days from planned start Day 0 = `2027-01-04`; all critical activities have Total Float = `0.00 days`)*

| Sequence | ID | Activity Name | Te (days) | ES | EF | LS | LF | Total Float | $\sigma^2$ |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | `WP-13` | Sprint Planning & Board Tracking | 2.00 | 0.00 | 2.00 | 0.00 | 2.00 | 0.00 | 0.11 |
| 2 | `WP-14` | Requirements Baseline & Scope Spec | 3.00 | 2.00 | 5.00 | 2.00 | 5.00 | 0.00 | 0.11 |
| 3 | `WP-15` | System Architecture, ERD & UML Models | 5.33 | 5.00 | 10.33 | 5.00 | 10.33 | 0.00 | 0.44 |
| 4 | `WP-01` | Equipment Catalog & Lab Room Setup | 3.17 | 10.33 | 13.50 | 10.33 | 13.50 | 0.00 | 0.25 |
| 5 | `WP-03` | Real-time Slot Calendar UI | 4.33 | 13.50 | 17.83 | 13.50 | 17.83 | 0.00 | 0.44 |
| 6 | `WP-04` | Booking Submission, Modify & Cancel | 4.17 | 17.83 | 22.00 | 17.83 | 22.00 | 0.00 | 0.25 |
| 7 | `WP-05` | Atomic Conflict & Cooldown Engine | 6.33 | 22.00 | 28.33 | 22.00 | 28.33 | 0.00 | 1.00 |
| 8 | `WP-09` | Maintenance Preemption & Cascade | 5.17 | 28.33 | 33.50 | 28.33 | 33.50 | 0.00 | 0.69 |
| 9 | `WP-16` | Unit & Concurrency Conflict Testing | 4.33 | 33.50 | 37.83 | 33.50 | 37.83 | 0.00 | 0.44 |
| 10 | `WP-17` | System Integration & UAT Verification | 3.17 | 37.83 | 41.00 | 37.83 | 41.00 | 0.00 | 0.25 |
| — | `MS-4` | Sprint 3 Review (Milestone) | 0.00 | 41.00 | 41.00 | 41.00 | 41.00 | 0.00 | 0.00 |
| 11 | `WP-18` | CI/CD Pipeline, Deploy & Lab Docs | 3.00 | 41.00 | 44.00 | 41.00 | 44.00 | 0.00 | 0.11 |
| — | `MS-5` | Final Project Release & Sign-off | 0.00 | 44.00 | 44.00 | 44.00 | 44.00 | 0.00 | 0.00 |
| **Total** | — | **Critical Path Summary** | **44.00** | — | — | — | — | — | **4.11** |

- **Critical Path Duration:** **44.00 working days** (**352.00 hours**)
- **Critical Path Standard Deviation:** $\sigma_{\text{CP}} = \sqrt{4.1111} = \mathbf{2.03\text{ days}}$ (assuming task independence)

### Detailed COCOMO vs. PERT Reconciliation
1. **Commercial-Equivalent Effort (COCOMO = 14.65 PM / 2,343.84 hrs):** Models full institutional/commercial software delivery for 5.60 KLOC, including multi-developer coordination (`2.11 FTE`), formal phase-gate reviews, security/load hardening, and production support overhead.
2. **Academic MVP Effort (PERT = 3.33 PM / 533.33 hrs):** Bottom-up sum of the 18 scoped solo work packages (`WP-01`–`WP-18`) excluding multi-team communication overhead, multi-round enterprise regression cycles, and external viva preparation.
3. **Key Metric Distinctions:**
   - **Total Task Effort / Sum of PERT Durations:** `533.33 person-hours` (`66.67 person-days`).
   - **Dependency-Based Critical Path:** `44.00 working days` (`352.00 hours`) assuming parallel branches run concurrently.
   - **Resource-Constrained Solo Duration:** `~67 working days` (`~3.05–3.35 months` at 20 days/month) when leveled to `1` human resource (`Shubham Rajput` at 100%).

## 11. Consistency Check Against Experiment 1

- **Project Title & Scope:** Identical (`Laboratory Equipment Booking and Conflict Management System`, modules `M1`–`M6`).
- **Actors & Owner:** Same 4 human actors + external Notification Service; single actual owner `Shubham Rajput`.
- **Backlog Traceability:** All 16 Experiment 1 user stories (`US-01`–`US-16`) map directly to `WP-01`–`WP-18` in `wbs-cross-reference.xlsx`.

---

## 12. Result & AI-Use Declaration

The project was decomposed into 18 canonical work packages across four WBS views satisfying the 100% rule (`wbs-*.drawio`, `wbs-dictionary.xlsx`, `wbs-cross-reference.xlsx`), estimated using Organic COCOMO (**5.60 KLOC → 14.65 PM, 6.93 months, 2.11 FTE, ₹8,78,941.40**) and Three-Point PERT (**66.67 days / 533.33 hours, $\sigma_{\text{total}} = 2.03 (critical path; portfolio 2.42)$ days**), and prepared for ProjectLibre scheduling (`project-plan.pod` / `gantt-chart.pdf`).

**AI-Use Declaration:** AI assisted with structuring the draw.io XML layouts, Excel formula templates (`cocomo-pert.xlsx`, `wbs-cross-reference.xlsx`), and report formatting. All KLOC, PERT `O/M/P` estimates, and schedule decisions are marked for final student review by Shubham Rajput.
