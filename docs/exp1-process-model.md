# Experiment 1 — Process Model Selection (REVISED LOCAL BASELINE APPROVED; REMOTE SYNCHRONIZATION PENDING)

Manual date: 9 December 2026. Prepared: 16 December 2026. Student: Shubham Rajput, VIT Vellore, SCOPE. Faculty: Prof. Anil Kumar K. The student undertakes Product Owner, Architect, Quality Lead, Scrum Master, Repository Owner, Developer, Tester, DevOps and Documentation Lead responsibilities; these are roles of one person.

## Aim and tools
Select a suitable process model using project characteristics and a weighted matrix. Tools observed: Git 2.15.0, Python 3.14.8, LibreOfficeDev 26.8.0.0.alpha0.

## Project description
# Project scope — student-approved proposed design

Laboratory Equipment Booking and Conflict Management System. A solo-built web application will manage equipment availability, reservation requests, approval, maintenance blocks, usage records, and notifications. Actors: Researcher or Student, Laboratory In-charge, Administrator, and Maintenance Technician. Email is an external notification service. The central design rule rejects overlapping approved reservations and maintenance windows using transactional checks.

In scope: access management, catalog, availability, reservation, conflict detection, maintenance, approval, usage, notifications, audit, and basic reporting. Out of scope: payment, physical sensor integration, cross-institution federation, and live production deployment. Assumed stack: Python web API, SQLite for prototype, web UI. The user explicitly approved the revised local baseline after comparison with the earlier published version on 16 December 2026; faculty approval and batch uniqueness remain unverified.


## Project characteristics
Proposed ratings: clarity 3, change 4, technical risk 4, early delivery 4, feedback availability 2, documentation 4. The ratings reflect uncertain approval rules and concurrency risk; stakeholder access is unverified.

## Models considered
Waterfall: sequential, strong documentation but late feedback. V-Model: matched tests for each phase, strong verification but limited change tolerance. Incremental: deliver functional slices early. Prototyping: validate uncertain interfaces quickly, but disposable prototypes must not become production code without redesign. Spiral: risk-driven loops, useful for complex high-risk work but overhead is high for one student. Unified Process/RUP: iterative, architecture-led and traceable, but documentation overhead can be heavy. Scrum: fixed iterations, backlog and reviews, but conventional team accountabilities do not fit one person. XP: tests, refactoring and continuous integration improve quality; pair programming is unavailable. Kanban: visible flow and WIP limits, flexible but fewer fixed checkpoints.

Shortlist: Incremental, Prototyping, Spiral, Scrum tailored, Kanban, V-Model. Scores and individual criteria are editable in [the matrix](exp1-assets/decision-matrix.xlsx).

## Weighted decision matrix and calculation
Weights: Change accommodation 25%, Early delivery 20%, Feedback 15%, Risk management 15%, Solo suitability 15%, Documentation 10%. Scores: Incremental 4.20, Scrum tailored 4.20, Prototyping 4.05, Kanban 4.05, Spiral 3.65, V-Model 2.75. Proposed joint leaders: Incremental and Scrum tailored (tie). For Incremental, weighted score = (25×4 + 20×5 + 15×4 + 15×3 + 15×5 + 10×4)/100 = 4.20. The actual workbook weights are 25, 20, 15, 15, 15 and 10, totaling 100. The user approved the revised local baseline after seeing the old/new comparison.

## Selection and tailoring
Incremental and Scrum tailored tie at 4.20. A justified hybrid is incremental delivery with a solo, Scrum-inspired planning and review cadence. This is not a conventional Scrum team. Recheck the ranking after student adjustments. Use two-week software iterations with a weekly solo progress review; course experiments remain separately tracked as academic sprints. Collect feedback only when an actual stakeholder is available. Maintain backlog, acceptance criteria, tests, a risk log and versioned documentation. Definition of Done: acceptance criteria met, test evidence recorded, documentation updated.

## Risks and mitigation
Conflict race: use atomic reservation checks and integration tests. Scope growth: prioritize a minimal booking flow. Missing stakeholder feedback: mark assumptions explicitly and seek faculty/student review. Solo overload: limit work in progress to one implementation package.

## Result and integrity
A proposed selection and editable matrix were prepared; faculty approval, Projects board synchronization and remote tag alignment remain pending. No previous experiment baseline exists. AI drafted and calculated this record; the student approved the proposed design on 16 December 2026.

## Procedure and outputs
The project was matched to Project 10 in the faculty list. Six characteristics were rated, six models shortlisted, weights checked at 100, and 1–5 scores independently recomputed. Fifteen user stories were written with acceptance criteria. The existing public repository has 22 issues from the earlier 16-story baseline. The Projects board and revised issues have not been synchronized because the stored CLI token is invalid. Source: faculty Experiment 1, pages 2 and 5–8.

## Artifact captions and consistency
Table 1: Weighted decision matrix in `exp1-assets/decision-matrix.xlsx`. Table 2: Product backlog in `exp1-assets/product-backlog.csv`. This experiment establishes the baseline; no earlier experiment exists. The same title, actors and booking-conflict rule are used in Experiment 2.

## Repository and AI-use declaration
Repository URL: https://github.com/shubhamrajput74/software-engineering-lab-24bce0869. Remote exp1-final points to 7ecd786 from the earlier baseline; local exp1-final points to 49ab942 from the revised baseline. The published tag has not been moved. AI explained process models, drafted the matrix and backlog, calculated scores, and checked consistency. The student approved the proposed design on 16 December 2026. Faculty approval and batch uniqueness have not been verified.

## Baseline reconciliation and complete backlog

The earlier published main branch uses 16 stories, 18 work packages, 5.60 KLOC and Scrum Solo-Tailored. The approved revised local baseline uses 15 stories, nine packages, 2.20 KLOC and incremental delivery with a solo Scrum-inspired cadence. The story-by-story and WP mapping, omitted advanced features and reasons are documented in `quality/baseline-reconciliation.md`. The complete current backlog is in `exp1-assets/product-backlog.csv` and `exp1-assets/product-backlog.xlsx`; the corrected academic table is in the final Experiment 1 PDF. The remote issues are not yet identical.
