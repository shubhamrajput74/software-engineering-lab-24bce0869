# Experiment 1: Analysis and Identification of Suitable Process Models

| Field | Details |
|---|---|
| **Experiment Number** | 1 of 10 |
| **Experiment Title** | Analysis and Identification of Suitable Process Models |
| **Lab Manual Date** | 9 December 2026 *(printed in faculty manual)* |
| **Actual Execution Date** | 16 December 2026 *(prepared for student review)* |
| **Course** | BCSE301P — Software Engineering Lab |
| **Faculty** | Prof. Anil Kumar K, SCOPE, VIT Vellore |
| **Student** | Shubham Rajput |
| **Project Mode** | Individual / Solo Project (Team Size: 1) |
| **Repository** | `https://github.com/shubhamrajput74/software-engineering-lab-24bce0869` *(remote configured; push pending auth)* |
| **Git Tag** | `exp1-final` *(pending student review before tagging)* |

---

## Aim

To analyse the characteristics of the project (**Laboratory Equipment Booking and Conflict Management System**) and select, with written justification and quantitative evaluation, the most suitable software process model, then tailor it for an individual developer.

---

## Tools Used

| Tool | Purpose | Version / Status |
|---|---|---|
| **Microsoft Excel** / `openpyxl` | Editable weighted decision matrix (`decision-matrix.xlsx`) with `SUMPRODUCT`, `RANK`, validation formulas, and comparison chart | Microsoft Excel (macOS) / `openpyxl 3.1.5` |
| **Git** | Local version control, feature branches, and tagging | `git version 2.15.0` |
| **GitHub CLI (`gh`)** | Repository & GitHub Projects board management | `gh version 2.102.0` |
| **Markdown / Microsoft Word** | Lab report (`docs/exp1-process-model.md`) and formatted academic record | `python-docx 1.2.0` |

---

## Brief Theory

A **software process model** is a structured framework of activities, actions, tasks, milestones, and work products required to engineer high-quality software. No single process model is universally optimal; selection depends on requirement stability, expected change, technical and concurrency risks, delivery urgency, user feedback availability, and documentation or compliance needs.

Broadly, process models fall into three families:
1. **Classical / Plan-Driven Models (Waterfall, V-Model):** Execute phases sequentially with formal phase-gate documentation. They excel when requirements are fixed and regulatory traceability is paramount, but struggle when requirements evolve or early working software is needed.
2. **Evolutionary / Iterative Models (Incremental, Prototyping, Spiral, RUP):** Deliver software in planned increments or repeated risk-driven/prototype cycles. They reduce requirement uncertainty and deliver partial value early, though unmanaged prototyping can accumulate technical debt.
3. **Agile Models (Scrum, Extreme Programming, Kanban):** Emphasize short time-boxed iterations (sprints) or continuous flow, frequent stakeholder feedback, working software over comprehensive documentation, and rapid adaptation to change. In practice, engineering teams tailor or combine models (e.g., Scrum with a Sprint 0 prototype and explicit documentation in the Definition of Done).

---

## Procedure Followed

1. **Project Selection & Scope Definition:** Selected provisional Project 10 (*Laboratory Equipment Booking and Conflict Management System*) from the faculty project list and documented the single-source-of-truth specification in [project-scope.md](exp1-assets/project-scope.md).
2. **Characteristic Evaluation:** Rated the project from 1 (low) to 5 (high) across all six faculty-prescribed factors.
3. **Model Survey & Shortlisting:** Reviewed all nine process models from the lab manual and shortlisted six candidates (`Waterfall`, `V-Model`, `Incremental`, `Prototyping`, `Spiral`, `Scrum (Solo-Tailored)`).
4. **Weighted Decision Matrix:** Defined six criteria with weights summing to 100, scored each shortlisted model (1–5), and computed weighted scores in [decision-matrix.xlsx](exp1-assets/decision-matrix.xlsx) using `SUMPRODUCT(Weights, Scores) / 100`.
5. **Sensitivity Check & Selection:** Verified that the winning model remained robust under alternative weightings and selected **Scrum (Tailored for Solo Developer)** with a Sprint 0 UI prototype.
6. **Process Tailoring & Backlog:** Defined solo-adapted Scrum practices, created a 16-story product backlog in [product-backlog.csv](exp1-assets/product-backlog.csv), and documented risks and mitigations.

*Deviation for Individual Project:* Because Team Size = 1, multi-person Scrum ceremonies (group stand-ups, peer PR reviews) are adapted to solo daily progress checks, self-review checklists, and automated validation scripts.

---

## 1. Project Title, Team Members and Roles

- **Project Title:** Laboratory Equipment Booking and Conflict Management System
- **Project Type:** Individual / Solo Project (Team Size = 1)
- **Student:** Shubham Rajput

All functional responsibilities are undertaken by **Shubham Rajput** (these represent multiple functional responsibilities of one student, not separate team members):

| Functional Role | Assigned Person | Key Responsibilities |
|---|---|---|
| Product Owner | Shubham Rajput | Maintains requirements, product backlog, and scope consistency across Experiments 1–10 |
| Architect | Shubham Rajput | Leads system modelling (WBS, ERD, DFD, UML, architecture) |
| Quality Lead | Shubham Rajput | Reviews diagrams for cross-experiment consistency; leads testing in Exp 9 |
| Scrum Master & Repository Owner | Shubham Rajput | Manages sprint/board tracking, Git branches, commits, and tags |
| Developer | Shubham Rajput | Implements core modules and automation scripts |
| Tester | Shubham Rajput | Executes unit, integration, and acceptance tests |
| DevOps & Deployment | Shubham Rajput | Configures CI workflows and deployment |
| Documentation Lead | Shubham Rajput | Prepares lab records and viva documentation |

---

## 2. Project Description

The **Laboratory Equipment Booking and Conflict Management System** is a web-based platform designed for university research and teaching laboratories to manage shared high-value instruments. **Researchers and Students** browse the equipment catalog, inspect real-time slot availability, submit reservations, and check in/out for usage; **Laboratory In-charges** review and approve booking requests while enforcing safety prerequisites; **Maintenance Technicians** schedule preventive and corrective maintenance windows and update instrument readiness; and **Administrators** manage equipment inventories, lab rooms, role-based access, and utilization reports. An external **Email / Notification Service** dispatches automated confirmations, approvals, reminders, and conflict alerts. The system's primary design challenge is **preventing conflicting equipment bookings, including reservations that overlap with scheduled maintenance windows**, through atomic interval-overlap validation and deterministic maintenance preemption.

---

## 3. Project Characteristics

*(Proposed ratings for student review; scale: 1 = Low to 5 = High)*

| # | Factor | Proposed Rating | Meaning of Rating | Project-Specific Justification | Evidence / Assumption |
|---|---|---|---|---|---|
| 1 | **Requirement clarity** | **4 / 5** | High | Core workflows (catalog, slot booking, conflict check, maintenance block, approval, usage log) are well understood; only edge-case preemption/cooldown rules need refinement. | Derived from Project 10 scope & university lab workflows |
| 2 | **Expected requirement change** | **3 / 5** | Moderate | Lab in-charges may refine buffer durations, safety prerequisite checks, and notification triggers after reviewing working builds. | Typical campus lab policy feedback assumption |
| 3 | **Technical risk** | **3 / 5** | Moderate | Concurrency-safe interval-overlap detection (`[start, end)`) across bookings and maintenance windows requires transactional locking, though standard web tech suffices. | Primary design challenge in Project 10 |
| 4 | **Need for early delivery** | **4 / 5** | High | Delivering the catalog and conflict-free booking engine early lets lab staff validate core scheduling before reporting and reminders are added. | Incremental campus adoption assumption |
| 5 | **Availability of users for feedback** | **4 / 5** | High | Students, researchers, and lab in-charges are accessible on campus for sprint-end demonstrations and usability feedback. | University campus environment |
| 6 | **Need for formal documentation or compliance** | **3 / 5** | Moderate | Safety prerequisites, usage audit trails, and BCSE301P UML deliverables (Exps 3–9) require structured docs without aerospace-level regulation. | BCSE301P syllabus & lab safety accountability |

---

## 4. Models Considered

All nine process models from the faculty manual were evaluated:

1. **Waterfall** *(Shortlisted)*: Sequential phases (requirements → design → code → test → deploy). Strong documentation, but poor at handling policy changes or delivering early working software.
2. **V-Model** *(Shortlisted)*: Links each specification/design phase to a corresponding test level (unit, integration, system, acceptance). Strong traceability, but rigid against mid-project changes and late to deliver usable software.
3. **Incremental** *(Shortlisted)*: Delivers the system in planned feature slices (e.g., Catalog+Booking first, then Approvals+Maintenance). Fits solo work well, though less adaptive to intra-increment feedback than Scrum.
4. **Prototyping** *(Shortlisted)*: Rapidly builds UI mockups/prototypes to clarify requirements with users. Excellent for calendar/conflict UX feedback, but weak on documentation and risky if throwaway code is evolved without concurrency controls.
5. **Spiral** *(Shortlisted)*: Risk-driven cycles of planning, risk analysis, engineering, and evaluation. Strongest for concurrency/preemption risk control, but its formal risk-analysis ceremony is heavy for a single student.
6. **Unified Process (RUP)**: Use-case-driven, iterative phases (Inception, Elaboration, Construction, Transition). Well suited to object-oriented systems, but too heavyweight for a solo 1-semester lab project. *(Not shortlisted)*
7. **Scrum (Tailored for Solo Developer)** *(Shortlisted)*: Time-boxed 2-week sprints delivering tested increments from a prioritized Product Backlog, adapted for a single student via GitHub Projects and daily self-checks.
8. **Extreme Programming (XP)**: Engineering-focused Agile practices (TDD, CI, pair programming, small releases). Pair programming is inapplicable to a solo developer, though TDD and CI are adopted as engineering practices. *(Not shortlisted as standalone model)*
9. **Kanban**: Continuous flow with WIP limits on a visual board. Ideal for support/maintenance queues, but lacks fixed sprint goals and milestone cadence needed for academic lab tracking. *(Not shortlisted)*

---

## 5. Weighted Decision Matrix and Calculations

The editable workbook is stored at [decision-matrix.xlsx](exp1-assets/decision-matrix.xlsx). Weights sum to **100**; scores range from **1** (very poor fit) to **5** (excellent fit).

$$\text{Weighted Score} = \frac{\sum_{i=1}^{6} (\text{Weight}_i \times \text{Score}_i)}{100}$$

| Criterion | Weight (%) | Waterfall | V-Model | Incremental | Prototyping | Spiral | Scrum (Solo-Tailored) |
|---|---:|---:|---:|---:|---:|---:|---:|
| C1: Accommodating changing requirements | 20 | 1 | 1 | 3 | 4 | 4 | **5** |
| C2: Early delivery of working software | 20 | 1 | 1 | 4 | 3 | 2 | **5** |
| C3: User feedback | 15 | 1 | 2 | 3 | 5 | 3 | **5** |
| C4: Technical risk management | 15 | 2 | 3 | 3 | 2 | **5** | 4 |
| C5: Suitability for a solo student | 15 | 3 | 3 | **4** | **4** | 2 | **4** |
| C6: Documentation and traceability | 15 | **5** | **5** | 3 | 2 | 4 | 3 |
| **Weighted Score (out of 5.00)** | **100** | **2.05** | **2.35** | **3.35** | **3.35** | **3.30** | **4.40** |
| **Rank** | — | **6** | **5** | **2 (tie)** | **2 (tie)** | **4** | **1** |

### Worked Mathematical Example — Scrum (Solo-Tailored)

$$\text{Weighted Score} = \frac{(20 \times 5) + (20 \times 5) + (15 \times 5) + (15 \times 4) + (15 \times 4) + (15 \times 3)}{100} = \frac{100 + 100 + 75 + 60 + 60 + 45}{100} = \frac{440}{100} = \mathbf{4.40}$$

Sensitivity analysis in [decision-matrix.xlsx](exp1-assets/decision-matrix.xlsx) (`Sensitivity Analysis` sheet) confirms that **Scrum (Solo-Tailored)** remains Rank 1 under Baseline (4.40), Documentation-Heavy (4.20), Risk-Heavy (4.35), and Equal-Weight (4.33) profiles.

---

## 6. Selected Model and Justification

**Selected Model:** **Scrum (Tailored for Solo Developer)**, enhanced with a **1-week Sprint 0 UI Prototype** and **Documentation-in-DoD**.

### Project-Specific Reasons for Selection
1. **De-risking the Conflict Engine Early (Sprint 1):** The primary design challenge—atomic interval-overlap detection across reservations and maintenance blocks—is tackled in Sprint 1 rather than deferred to the end as in Waterfall/V-Model.
2. **Early Value & Iterative Policy Refinement:** Delivering Equipment Catalog (M1) and Conflict-Free Booking (M2) in Sprint 1 lets researchers and lab in-charges validate slot rules and cooldown buffers early, while Approvals (M3) and Maintenance Preemption (M4) follow in Sprint 2.
3. **Solo-Developer Feasibility:** When stripped of multi-person meeting overhead and paired with a GitHub Projects board, Scrum provides disciplined 2-week time-boxes and clear scope boundaries for one student.
4. **Hybrid Mitigation of Weaknesses:** Because Incremental and Prototyping tied for 2nd place (3.35), incorporating a **Sprint 0 UI Prototype** validates the calendar/conflict-warning UX upfront, while **V-Model-style traceability in the Definition of Done** ensures Experiments 3–9 UML/ERD/DFD artifacts stay synchronized.

---

## 7. Tailoring (Solo-Adapted Scrum Plan)

| Tailoring Element | Solo-Adapted Practice |
|---|---|
| **Iteration Length** | **Sprint 0 (1 week):** UI prototype for calendar & conflict alerts. **Sprints 1–3 (2 weeks each):** Feature increments. *(Academic tracking: each BCSE301P experiment is tracked as a sprint on the GitHub Projects board per lab manual convention.)* |
| **Sprint Planning** | At the start of each sprint, select prioritized stories from [product-backlog.csv](exp1-assets/product-backlog.csv) matching solo capacity (~16–22 story points/sprint). |
| **Daily Progress Review** | Replace team stand-up with a 10-minute daily individual check: update GitHub Projects board (`Backlog → Sprint → In progress → Review → Done`) and log blockers. |
| **Review Checkpoints** | End-of-sprint demo/self-evaluation against `Given–When–Then` acceptance criteria; gather campus user feedback where available. |
| **Retrospective** | Brief end-of-sprint written reflection on estimation accuracy, tooling issues, and process improvements. |
| **Artifacts** | Product Backlog (`product-backlog.csv`), Sprint Backlog (GitHub Projects `Sprint` column), Working Increment + Updated UML/ERD/DFD docs. |
| **Definition of Done (DoD)** | (1) Acceptance criteria verified; (2) Unit/integration tests pass; (3) No conflict-engine regressions; (4) Relevant Exp 3–8 models updated; (5) Committed via PR/branch with clean message. |
| **Version Control & CI** | Feature branches (`feature/expN-...`), conventional commits, automated checklist/validation checks, and assessment tags (`exp1-final`, `exp2-final`, ...). |
| **Deliverables (Exps 2–10)** | Exp 2: WBS & Estimation; Exp 3: ERD; Exp 4: DFD; Exp 5: State/Activity; Exp 6: Use-Case/Class; Exp 7: Sequence/Communication; Exp 8: Architecture; Exp 9: Testing; Exp 10: UI. |

---

## 8. Risks and Mitigation

| Risk | Impact | Likelihood | Mitigation Strategy |
|---|---|---|---|
| **Documentation drift** (Scrum weakness) | High | Medium | Include "update relevant Exp 3–8 UML/ERD/DFD docs" in every sprint's Definition of Done. |
| **Scope creep** across 10 lab experiments | High | Medium | Freeze core scope in `project-scope.md`; defer out-of-scope items (payments, IoT locks) strictly. |
| **Solo-developer blind spots** (no peer reviewer) | Medium | High | Use structured self-review checklists, automated validation scripts, and `Given–When–Then` negative test cases (`US-06`, `US-07`, `US-12`). |
| **Concurrency / race-condition bugs** in booking | High | Medium | Prototype and stress-test atomic DB interval locking in Sprint 1 before building secondary modules. |
| **Schedule overrun** due to academic workload | Medium | Medium | Resource-level all tasks to 100% of one student's capacity (verified in Experiment 2). |

---

## Consistency Check

- **Previous Experiment:** None — Experiment 1 establishes the baseline project scope, actors (`ACT-01` to `ACT-04`, `EXT-01`), modules (`M1`–`M6`), and 16-story product backlog (`US-01` to `US-16`) for all subsequent experiments.

## Result

The characteristics of the **Laboratory Equipment Booking and Conflict Management System** were evaluated across all six prescribed factors, six process models were compared in an editable weighted decision matrix ([decision-matrix.xlsx](exp1-assets/decision-matrix.xlsx)), and **Scrum (Tailored for Solo Developer)** was selected with a weighted score of **4.40 / 5.00** (verified via sensitivity analysis), accompanied by a 16-story product backlog ([product-backlog.csv](exp1-assets/product-backlog.csv)) and solo-project tailoring plan.

## Repository Link & Tag

- **Repository:** `https://github.com/shubhamrajput74/software-engineering-lab-24bce0869` *(remote configured; push pending auth)*
- **Target Tag:** `exp1-final` *(to be applied after student review)*

## AI-Use Declaration

In accordance with BCSE301P academic integrity guidelines:
- **Requested from AI:** Explanation of process model trade-offs, structuring the 7-sheet Excel decision matrix with formulas, formatting the 16-story backlog CSV, and drafting report/viva templates.
- **Accepted / Reviewed:** Accepted the `SUMPRODUCT` formula structure, sensitivity analysis layout, and `Given–When–Then` negative scenarios for conflict detection (`US-06`, `US-07`, `US-12`); all project-specific ratings, weights, scores, and scope decisions are marked for final student approval by Shubham Rajput.
- **Personal Data:** Kept student registration number out of public repository documentation.
