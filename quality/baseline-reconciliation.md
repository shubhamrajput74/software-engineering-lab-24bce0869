# Baseline reconciliation — 16 December 2026

## Decision and source

The user explicitly approved the revised local baseline after being shown both sets of counts and model choices. The published main branch was downloaded from the existing public repository on 16 December 2026 for comparison. The remote remains an older, divergent version pending authenticated synchronization. No faculty approval is claimed.

| Item | Published main (earlier) | Approved local baseline | Reason for difference |
|---|---|---|---|
| User stories | 16 | 15 | AI redrafted and consolidated the backlog for a smaller prototype. |
| Canonical WPs | 18 | 9 | AI grouped feature work into delivery packages and added planning/design/test/release packages. |
| Size | 5.60 KLOC | 2.20 KLOC | Earlier estimate assumed FastAPI, React/TypeScript and PostgreSQL plus advanced workflows; revised prototype assumes Python API, SQLite and a simpler web UI. Neither is measured source LOC. |
| Process | Scrum Solo-Tailored, 4.40 | Incremental + solo Scrum cadence, 4.20 tie | AI changed candidate scores and criteria. Student approved the revised choice; workbook weights verified as 25/20/15/15/15/10 = 100. |
| PERT | 533.33 hours | 456 hours | Fewer and broader packages with reduced feature detail; not a like-for-like productivity gain. |

## Story mapping

| Earlier story | Revised story | Treatment |
|---|---|---|
| US-01 equipment creation | S10 | Merged into administration. Safety prerequisite detail not explicit. |
| US-02 equipment search | S02 | Retained at prototype level. |
| US-03 decommissioning | S10 | Merged; decommissioning detail not explicit. |
| US-04 real-time calendar | S02, S12 | Simplified to availability and maintenance display; real-time behavior not explicit. |
| US-05 reservation request | S03 | Retained. |
| US-06 booking/cooldown conflict | S04 | Booking overlap retained; cooldown buffer omitted. |
| US-07 maintenance conflict | S05, S12 | Retained. |
| US-08 modify/cancel with cutoff | S07, S14 | Split; cutoff rule omitted. |
| US-09 approval/prerequisites | S06, S13 | Approval retained; safety prerequisite checks not explicit. |
| US-10 checkout/condition | S09 | Retained. |
| US-11 maintenance scheduling | S05 | Simplified to block creation. |
| US-12 urgent preemption | — | Omitted from revised prototype. |
| US-13 status/repair log | S05, S10 | Simplified; repair details not explicit. |
| US-14 notifications | S08 | Simplified to booking status; reminders and maintenance alerts omitted. |
| US-15 role permissions | S01, S10 | Retained in simplified form. |
| US-16 utilization/conflict report | S15 | Usage export retained; conflict rejection analytics omitted. |

The revised 15 stories cover the revised prototype scope. They do not fully cover the earlier advanced scope. The omitted features must not be claimed as delivered.

## Work package mapping

| Earlier packages | Revised package | Treatment |
|---|---|---|
| WP-01, 02, 11 | WP04 | Catalog, search and access grouped. |
| WP-03, 04, 05 | WP05 | Calendar and booking/conflict grouped. |
| WP-06, 08, 09 | WP06 | Approval and maintenance grouped; urgent preemption omitted. |
| WP-07, 10, 12 | WP07 | Usage, notifications and reporting grouped. |
| WP-13, 14 | WP01, WP02 | Planning and requirements separated. |
| WP-15 | WP03 | Architecture and data design. |
| WP-16, 17 | WP08 | Verification grouped. |
| WP-18 | WP09 | Release and documentation. |

The local nine-package schedule totals 456 hours. The narrower size and PERT figures reflect the revised prototype assumptions; the 5.49 PM COCOMO estimate remains a separate empirical model and exceeds the bottom-up 2.85 PM estimate by about 1.93 times. This difference is disclosed, not adjusted away.
