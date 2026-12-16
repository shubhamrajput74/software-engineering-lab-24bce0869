# Quality Assurance & Validation Report (Faculty Rubric Audit)

## Assessment Rubric Summary (10 Marks per Experiment)
- **Preparation & understanding (2):** Complete viva guides (`viva-questions.md`) and theory sections prepared.
- **Correctness of the model (4):** All 6 characteristics, 6 shortlisted models, `SUMPRODUCT` weights=100, 16 stories, 18 WPs, 100% rule checks (`CHK-01`–`CHK-07` PASS), COCOMO & PERT formulas (`VAL-01`–`VAL-05` PASS).
- **Effective use of the tool (2):** Native `.xlsx` with live formulas/charts, native `.drawio` + PNG/PDF exports verified visually. **Blocker:** Native ProjectLibre `.pod`, `gantt-chart.pdf`, and GUI screenshots require manual save/capture due to macOS Accessibility/Screen Recording permissions.
- **Record and viva (2):** Local `.docx` and `.pdf` lab records formatted to A4 academic standard, clearly marked as drafts pending student review.

## Plausible Mark Deduction Risks (To Resolve Before Submission)
1. **ProjectLibre `.pod` & `gantt-chart.pdf`:** Currently `/tmp/project-plan.xml` is imported in ProjectLibre; student must save `docs/exp2-wbs/project-plan.pod`, level/save baseline, and export `docs/exp2-wbs/gantt-chart.pdf`.
2. **GitHub Repository, Board & Tags:** Remote repo creation, GitHub Projects board (`Backlog/Sprint/In progress/Review/Done`), and `exp1-final` / `exp2-final` tags await student authorization and review.
3. **Application Screenshots:** `E1-*` and `E2-*` screenshots require macOS Screen Recording permission or manual capture by the student.
