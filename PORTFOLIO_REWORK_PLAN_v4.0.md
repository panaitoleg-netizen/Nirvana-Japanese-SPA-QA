# Nirvana QA Portfolio — Rework Plan v4.0

**Baseline reviewed:** `main` at commit `75d9ef3d10a7f8930864ddd0949e87a1b74152ad`  
**Review date:** 21 December 2026  
**Review type:** Documentation and repository consistency audit  
**Status:** Rework in progress — no new test execution or defect retest is claimed.

## 1. Preserved project baseline

The current repository describes the following historical work:

- 112 exploratory execution records (`EX-001`–`EX-112`).
- 80 selected completed checks: 71 PASS and 9 FAIL.
- Six confirmed open defects.
- 60 RTM requirement rows: 37 PASS, 8 FAIL, 11 NOT TESTED and 4 DEFERRED.
- 44 evidence IDs indexed; 14 screenshot files physically included (`EVID-031`–`EVID-044`).

The 80 selected checks are a retrospective structured subset of the exploratory records. They were not rerun during documentation preparation. The 71/80 figure must not be presented as a fresh formal execution pass rate.

## 2. Findings from the initial review

| ID | Priority | Finding | Required action |
|---|---|---|---|
| NR-001 | High | Test Summary Report v3.1 states 30 evidence inventory entries, while the current README and evidence update index state 44. | Reconcile the report with the current evidence register and distinguish indexed IDs from physically included files. |
| NR-002 | High | The repository contains 44 indexed evidence IDs but only 14 screenshot files. | Add the missing files only if the original evidence is available and approved for publication; otherwise retain explicit partial-bundle disclosure. |
| NR-003 | High | The README publication checklist has three unchecked items. | Keep public-release clearance conditional until synthetic-data, redistribution-rights and final evidence reviews are confirmed. |
| NR-004 | Medium | BUG-CHECK-002 is supported by destination screenshots, but the exact Privacy-link click path is based on tester confirmation. | Label evidence as indirect/contextual; do not describe it as direct transition proof. |
| NR-005 | Medium | The STD uses broad preconditions such as “use the page/state described in the test action” and some test steps are too high-level for independent reproduction. | Improve reproducibility where source records support exact steps; mark unavailable details as not recorded rather than inventing them. |
| NR-006 | Medium | SRS requirement numbering jumps from Group 11 to Group 15, and later sections jump from 7 to 10. | Normalize section/group numbering and separate Phase 1 requirements from Phase 2/deferred requirements. |
| NR-007 | Medium | Some SRS verification statements refer to an agreed/recorded viewport, but the exact viewport is not consistently recorded in the project baseline. | State the environment limitation and avoid implying a fixed viewport was used where it was not documented. |
| NR-008 | Medium | The SRS contains localization requirements while Phase 1/STP excludes Hebrew and Russian localization. | Retain these as explicitly deferred Phase 2 requirements and ensure RTM status and README scope agree. |

## 3. Rework principles

1. Preserve all source execution IDs, observed actual results and existing defect IDs.
2. Do not invent expected behavior where business rules are unclear.
3. Do not upgrade verbal confirmation to screenshot evidence.
4. Do not mark defects fixed without a separate retest record.
5. Do not claim new execution, regression, payment or order submission.
6. Keep author metadata out of published documents.
7. Make the README, SRS, STP, STD, RTM, registers and Test Summary Report agree.

## 4. Planned deliverables

- Revised README and repository navigation.
- Synchronized SRS and STP.
- Reproducibility-focused STD for the 80 selected historical checks.
- Reconciled RTM and scenario inventory.
- Reconciled execution, defect and evidence registers.
- Updated risk register and evidence quality register.
- Corrected Test Summary Report.
- Updated interview guide and concise portfolio summary.
- Final consistency checklist and change log.

## 5. Release gate

The project may be described as ready for public portfolio review only after document consistency checks are complete. It must not be described as fully cleared for public redistribution until screenshot contents, synthetic data and image redistribution rights have been manually confirmed.

**Current decision:** Rework is required before calling the package a fully finalized public portfolio.