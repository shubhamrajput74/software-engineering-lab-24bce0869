# Requirements Traceability Checklist (BCSE301P Exp 1 & Exp 2)

| Req ID | Source PDF & Page | Requirement / Deliverable | Output File | Verification Method | Status | Outstanding Action |
|---|---|---|---|---|---|---|
| R-1.1 | Exp 1, p. 1–2 | Project selection & single-source-of-truth scope (4+ actors, 1 external system, design challenge) | `docs/exp1-assets/project-scope.md` | Manual & cross-ref check | PREPARED FOR STUDENT REVIEW | Student confirms Project 10 scope |
| R-1.2 | Exp 1, p. 3 | Solo role assignment (all functional roles mapped to Shubham Rajput) | `docs/exp1-process-model.md` | Inspection | PREPARED FOR STUDENT REVIEW | Student review |
| R-1.3 | Exp 1, p. 4–5 | Six project characteristics rated 1–5 with justifications | `docs/exp1-process-model.md`, `decision-matrix.xlsx` | Range check [1,5] | PREPARED FOR STUDENT REVIEW | Student confirms ratings |
| R-1.4 | Exp 1, p. 4–5 | 9 models explained, 4–6 shortlisted | `docs/exp1-process-model.md` | Count check (6 shortlisted) | PREPARED FOR STUDENT REVIEW | Student review |
| R-1.5 | Exp 1, p. 5–6 | Editable weighted decision matrix (`SUMPRODUCT`, weights=100, chart, sensitivity) | `docs/exp1-assets/decision-matrix.xlsx` | Formula & validation check | PREPARED FOR STUDENT REVIEW | Open in Excel & verify |
| R-1.6 | Exp 1, p. 6 | Selected model justified + solo tailoring + risks & mitigations | `docs/exp1-process-model.md` | Rubric check (≥3 reasons) | PREPARED FOR STUDENT REVIEW | Student review |
| R-1.7 | Exp 1, p. 6–7 | Product backlog (≥10 user stories, Given–When–Then, negative scenarios) | `docs/exp1-assets/product-backlog.csv` | Row count (16 stories) | PREPARED FOR STUDENT REVIEW | Student review |
| R-1.8 | Exp 1, p. 6–7 | GitHub Projects board (Backlog, Sprint, In progress, Review, Done) | https://github.com/users/shubhamrajput74/projects/1 (22 items) | `gh project` CLI | COMPLETED AND VERIFIED | Capture board screenshot |
| R-1.9 | Exp 1, p. 6 | Viva preparation (8 official + project-specific Q&A) | `docs/exp1-assets/viva-questions.md` | Completeness check | PREPARED FOR STUDENT REVIEW | Student study |
| R-2.1 | Exp 2, p. 1–3 | Canonical 18 WPs (8–80 hrs) + 4 editable `.drawio` WBS views + PNG/PDF | `docs/exp2-wbs/wbs-*.drawio`, `diagrams/` | `draw.io` CLI export & visual inspection | COMPLETED AND VERIFIED | Student review of WPs |
| R-2.2 | Exp 2, p. 2 | WBS Dictionary (≥5 entries; all 18 included) | `docs/exp2-wbs/wbs-dictionary.xlsx` | Completeness check (18/18) | PREPARED FOR STUDENT REVIEW | Student review |
| R-2.3 | Exp 2, p. 1–2 | 100% Rule verification across all 4 views | `docs/exp2-wbs/wbs-cross-reference.xlsx` | Formula checks CHK-01..07 | COMPLETED AND VERIFIED | Student review |
| R-2.4 | Exp 2, p. 4, 6–8 | Basic COCOMO (Organic) & Three-Point PERT + Cost workbook | `docs/exp2-wbs/cocomo-pert.xlsx` | Formula checks VAL-01..05 | PREPARED FOR STUDENT REVIEW | Open in Excel & confirm |
| R-2.5 | Exp 2, p. 4–5 | Native ProjectLibre `.pod` & Gantt PDF (with baseline, critical path, leveling) | `docs/exp2-wbs/project-plan.pod`, `gantt-chart.pdf` | ProjectLibre UI save/export | BLOCKED (GUI automation) | Save `.pod` & export Gantt PDF from open ProjectLibre window (`/tmp/project-plan.xml` imported) |
| R-2.6 | Exp 1 & 2 | Genuine application screenshots | `docs/exp1-assets/screenshots/`, `docs/exp2-wbs/screenshots/` | Visual inspection | BLOCKED (macOS Screen Recording permission) | Capture screenshots after granting Screen Recording or manually |
| R-2.7 | Exp 2, p. 5 | Viva preparation (7 official + 4 additional Q&A) | `docs/exp2-wbs/viva-questions.md` | Completeness check | PREPARED FOR STUDENT REVIEW | Student study |
| R-3.1 | Exp 1 & 2, p. 7 | Git repo, PR workflow, `exp1-final` & `exp2-final` tags | https://github.com/shubhamrajput74/software-engineering-lab-24bce0869 (`exp1-final` pushed) | `git ls-remote`, `gh repo view` | PARTIAL (`exp1-final` pushed; `exp2-final` pending `.pod`) | Save `.pod` & tag `exp2-final` |
