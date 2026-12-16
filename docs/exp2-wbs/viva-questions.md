# Experiment 2 — Viva Preparation

**Course:** BCSE301P Software Engineering Lab  
**Student:** Shubham Rajput  
**Project:** Laboratory Equipment Booking and Conflict Management System  

---

## Part A: Official Faculty Viva Questions (Exp 2 Manual, p. 5)

### 1. State the 100% rule. Why does it matter?
The **100% rule** states that a Work Breakdown Structure (WBS) must include 100% of the work defined by the project scope—and nothing more—at every level of decomposition. The sum of the work at the child level must equal 100% of the parent element. It matters because:
- Missing work leads to underestimated effort, missed deadlines, and unbudgeted surprises.
- Extra/out-of-scope work ("gold plating") wastes solo developer time.
- Overlapping/duplicated work across branches causes double-counting in PERT and ProjectLibre schedules.

### 2. What makes a good work package?
A good work package is:
- **Right-sized:** Typically **8 to 80 hours** (in our project, 16.0 to 50.7 hours / 2.00 to 6.33 days).
- **Single-owner accountable:** Assigned to one owner (`Shubham Rajput`) with one clear functional role.
- **Deliverable-oriented:** Produces a concrete, verifiable output (e.g., `Atomic conflict-detection service`).
- **Estimable & testable:** Has clear `O/M/P` duration estimates and unambiguous acceptance criteria.

### 3. When is geographic WBS more useful than product WBS?
A **geographic WBS** is most useful when work is distributed across multiple physical sites, campuses, or offshore/onshore teams—for example, when hardware/backend teams work in one city and UI/QA teams work in another, or when timezone handoffs, regional compliance, and site-specific deployment logistics drive scheduling. *(Note: In our solo project, Vellore vs. Chennai is a hypothetical planning classification only; all work is performed by Shubham Rajput.)*

### 4. What are the three modes of COCOMO and how do they differ?
Basic COCOMO defines three development modes based on project size, team familiarity, and environment constraints:
- **Organic** ($a=2.4, b=1.05, c=2.5, d=0.38$): Small, experienced teams building familiar software in a flexible environment (used for our project: 5.60 KLOC → 14.65 PM).
- **Semi-detached** ($a=3.0, b=1.12, c=2.5, d=0.35$): Medium-sized teams with mixed experience and a mix of rigid and flexible requirements.
- **Embedded** ($a=3.6, b=1.20, c=2.5, d=0.32$): Tightly constrained hardware/software/regulatory systems (e.g., avionics, medical devices) where changes are costly.

### 5. Why does PERT weight the most likely value by four?
PERT models task duration using a **Beta distribution** approximation: $T_e = \frac{O + 4M + P}{6}$. Weighting the **most likely** estimate ($M$) by 4 anchors the expected duration around realistic normal conditions while still allowing optimistic ($O$) and pessimistic ($P$) extremes—especially right-skewed pessimistic delays—to pull the expected time appropriately.

### 6. What is the critical path, and what happens if a task on it slips?
The **critical path** is the longest sequence of dependent tasks from project start to project finish, having **zero total slack/float**. If any task on the critical path slips by $k$ days (and no corrective crashing/fast-tracking is done), the **entire project finish date slips by $k$ days**.

### 7. What is the difference between effort and duration?
- **Effort** is the total amount of work required to complete a task, measured in **person-hours, person-days, or person-months** (e.g., 533.33 hours = 66.67 person-days).
- **Duration** is the **calendar time** elapsed from start to finish, which depends on how many resources work in parallel and calendar constraints (working hours/weekends). For a solo developer (Team Size = 1), parallel tasks cannot overlap without overallocation, so solo-leveled duration is at least equal to total effort (~68 working days).

---

## Part B: Additional Viva Questions

### 8. Why are four WBS views necessary?
Each lens answers a different management question: **Product WBS** aligns with system architecture and modules; **Process WBS** aligns with SDLC phases (PM, Requirements, Design, Implementation, Testing, Deployment); **Geographic WBS** plans site/location allocation; and **Role WBS** clarifies functional accountability. Using the same 18 canonical work packages across all four proves scope completeness via the 100% rule.

### 9. Why do your COCOMO (14.65 PM) and PERT (3.33 PM) estimates differ?
**Basic COCOMO** is a **macro-level, top-down** industry model calibrated on full-scale commercial/institutional software (including formal reviews, organizational overhead, and 5.60 KLOC). **Three-point PERT** is a **micro-level, bottom-up** sum of our 18 scoped academic MVP work packages (66.67 person-days ≈ 3.33 PM). We report both transparently without artificially altering COCOMO constants.

### 10. What is resource leveling, and how did it affect your solo schedule?
**Resource leveling** resolves resource overallocations (periods where a single person is scheduled for >100% / >8 hrs/day across parallel tasks). Because `Shubham Rajput` is the sole resource (100% max units), parallel branches (e.g., `WP-02`, `WP-03`, `WP-08`, `WP-11` after `WP-01`/`WP-15`) must be sequenced rather than run simultaneously, extending calendar duration from the dependency-only critical path (~38 days) to the solo-leveled duration (~68 working days).

### 11. What is the purpose of saving a Baseline in ProjectLibre?
A **Baseline** captures a snapshot of the approved planned start dates, finish dates, durations, work, and costs before execution begins. During sprints, actual progress is compared against the baseline to measure schedule variance and detect critical-path slippage early.
