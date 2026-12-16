# Experiment 2 — WBS and Estimation (REVISED LOCAL BASELINE APPROVED; REMOTE SYNCHRONIZATION PENDING)

Manual date: 16 December 2026. Prepared: 16 December 2026. Student: Shubham Rajput,  Aim: decompose the proposed system and estimate effort, cost and schedule.

## Theory and procedure
The 100% rule requires each child set to cover its parent scope without overlap. Product, process, geographic and role views reorganize the same permanent work packages. Basic COCOMO organic mode estimates effort E=2.4×KLOC^1.05 person-months; D=2.5×E^0.38 months; staffing=E/D. PERT uses Te=(O+4M+P)/6, standard deviation=(P−O)/6 and variance=standard deviation squared.

## WBS
The canonical [register](work-package-register.csv) has nine packages, each owned by Shubham Rajput; all functional roles are one student's responsibilities. Geographic classifications Vellore and Chennai are hypothetical planning labels, not actual work locations or teams. Four editable draw.io views are in this folder. The proposed hours total 456. Each package is within 8–80 hours. Every package appears once in each view.

## Estimates
Module-wise proposed size: 2200 LOC, 2.20 KLOC. Organic COCOMO effort 5.49 person-months; nominal duration 4.78 months. Rate assumed ₹60,000 per person-month; this is theoretical labor cost, not student expenditure. One person cannot deliver the nominal parallel staffing implied by COCOMO.

PERT example WP01: (1+4×2+3)/6=2 days; standard deviation (3−1)/6=0.33 days; variance 0.11 days². Across all nine packages, expected work is 57 days × 8 hours = 456 hours, matching the register and the single-resource schedule. Full formulas and estimates are in [the workbook](cocomo-pert.xlsx). Bottom-up package durations and top-down COCOMO have different assumptions and are not forced to match.

## ProjectLibre and result
ProjectLibre 1.9.8 imported the matching nine-package schedule and saved a genuine native POD. The planned start is 4 January 2027 and finish is 23 March 2027, a serial 57 working-day dependency path with four zero-duration review milestones. The one human resource is Shubham Rajput at 100%. A baseline was saved and the Gantt was exported by ProjectLibre. The resource histogram did not display a curve during inspection, so allocation remains a validation limitation. The remote repository exists at https://github.com/shubhamrajput74/software-engineering-lab-24bce0869, but its earlier baseline has not been synchronized because GitHub CLI authentication is invalid. AI built the draft; the student approved the proposed design on 16 December 2026 but faculty approval and batch uniqueness are unverified.

## Procedure, figures and consistency
The nine-package canonical register was derived from the Experiment 1 stories. Each package appears exactly once in every WBS view. The ProjectLibre import uses the same WP01–WP09 identifiers and PERT durations, with finish-to-start dependencies and one 100%-available student resource. Figure 1–4: editable WBS views. Figure 5: ProjectLibre Gantt PDF. Figure 6: ProjectLibre network screenshot. The proposed January–March 2027 dates are future planning dates, not work-completion dates.

## Critical path and resource constraint
The serial dependency chain WP01→WP02→WP03→WP04→WP05→WP06→WP07→WP08→WP09 is the critical sequence; its tasks have no planned parallel slack. A slip to one task can move the finish unless time is recovered. Because the chain is serial and only one resource is assigned, no simultaneous work is scheduled by design. The histogram display was blank during inspection, so its visual proof remains incomplete.

## Repository and AI-use declaration
Repository URL: https://github.com/shubhamrajput74/software-engineering-lab-24bce0869. Local exp2-final points to 6d47861 before later corrections; no remote exp2-final tag was visible. AI drafted the models, workbook and interchange XML; ProjectLibre produced the native POD and Gantt PDF. The user explicitly approved the revised local baseline after comparison with the published baseline on 16 December 2026. Faculty approval and batch uniqueness have not been verified.

## Final verification status

The native file is `project-plan.pod`; the additional `project-plan.xml.pod` is an earlier save and not the required final path. `gantt-chart.pdf` is a three-page ProjectLibre export. The 57-day, Monday–Friday, no-additional-holidays plan starts 4 January 2027 and ends 23 March 2027. Four saved phase review milestones do not cover all six two-week iteration reviews; this needs an updated native schedule. The resource histogram was blank, and a final resource-usage view has not been captured. The earlier-import resource and network screenshots are retained only as historical evidence, not as final verification. See `quality/baseline-reconciliation.md` for the comparison with the remote 18-package version.
