# Nirvana Japanese SPA — Manual QA Portfolio

**Portfolio baseline:** v4.0 — documentation consistency rework  
**Scope:** Phase 1 — English-language desktop website  
**Project type:** Independent, QA-authored portfolio exercise; not an audit commissioned or approved by the website owner.

## Executive overview

This project documents risk-based exploratory manual testing of the public-facing Nirvana Japanese SPA website. It demonstrates requirements analysis, test design, execution recording, defect reporting, traceability, evidence classification and test reporting.

The portfolio preserves the original historical test work. The v4.0 rework is a documentation and consistency update; it is **not a new execution cycle**.

## Results at a glance

| Measure | Historical result | Interpretation |
|---|---:|---|
| Exploratory execution records | 112 | EX-001–EX-112 |
| Exploratory record outcomes | 90 PASS / 9 FAIL / 5 PARTIAL / 1 BLOCKED / 1 NOT TESTED / 6 OBSERVATION | Source execution-log totals |
| Selected completed checks structured as test cases | 80 | Curated from source records with PASS or FAIL |
| Selected check outcomes | 71 PASS / 9 FAIL | Retrospective subset; not rerun during documentation updates |
| Confirmed open defects | 6 | No fix or retest is claimed |
| RTM requirement rows | 60 | 37 PASS / 8 FAIL / 11 NOT TESTED / 4 DEFERRED |
| Evidence IDs indexed | 44 | EVID-001–EVID-044 |
| Screenshot files included | 14 | EVID-031–EVID-044 |

**Important distinction:** the 112 exploratory records, the 80 selected structured checks and the 60 RTM requirement rows are different units. The 71/80 result is not a new formal test-cycle pass rate and does not establish exhaustive website coverage.

## Scope

### In scope
- Homepage and main navigation
- Treatments and package catalogue, including selected categories and options
- Gift Certificates: amount/program/guest selections, preview, input boundaries and basket behavior
- About Us and Photo Gallery
- Company Policy and selected footer/contact links
- Safe basket add/view/update/remove behavior
- Checkout page visibility, required-field and client-side validation, consent controls and visible links before order submission

### Out of scope
- Hebrew/Russian localization verification (Phase 2)
- Mobile/tablet and responsive-layout coverage
- Regression testing and post-fix retesting
- Backend, API, database and third-party internals
- Order submission, payment-card entry, payment authorization, purchase confirmation, real transactions and iCount

## Open defects

| ID | Summary | Status |
|---|---|---|
| BUG-GC-001 | Greeting accepts more than 50 characters; remaining counter becomes negative | Open |
| BUG-GC-002 | Recipient name accepts more than the stated 40-character maximum | Open |
| BUG-PREM-001 | Premium Lotus “For One” option is disabled | Open |
| BUG-ABOUT-001 | Unexpected standalone “M” appears before “About us on TV” and persists after refresh | Open |
| BUG-CHECK-001 | Phone field accepts arbitrary characters and a one-digit value; accepted formats require product clarification | Open |
| BUG-CHECK-002 | Privacy link opens the Company Policy destination | Open |

The six defect records are retained as reported. Severity and priority are provisional wherever the source register says so. No defect is marked fixed.

## Evidence integrity

- 44 evidence IDs are indexed in the source registers.
- 14 screenshot files (EVID-031–EVID-044) are included in this repository.
- Earlier IDs EVID-001–EVID-030 are historical register references, not image files in this repository.
- Some checks are supported by tester verbal confirmation. These are explicitly distinguished from screenshot evidence.
- For BUG-CHECK-002, screenshots identify the Company Policy destination but do not independently prove the exact Privacy-link click path. The click path remains tester-reported.
- No evidence has been fabricated or upgraded from verbal confirmation to direct visual proof.

## Test environment and data

The historical context is macOS desktop / Google Chrome. Exact OS build, Chrome version and viewport were not consistently captured in the source execution log. They are therefore not invented or retroactively asserted.

Synthetic examples include fictional names, test@example.com, boundary strings and dummy phone values. Checkout exploration stopped before order submission. No real personal or payment data, purchase or transaction is claimed.

## Repository guide

| Path | Purpose |
|---|---|
| `docs/Nirvana_SRS_v3.2_Final.docx` | Original observation-based requirements baseline |
| `docs/Nirvana_STP_v3.2_Final.docx` | Original test plan |
| `docs/Nirvana_STD_v3.1_80_Completed_Test_Cases.docx` | Original 80 selected completed checks |
| `docs/Nirvana_Test_Summary_Report_v3.1.docx` | Original test summary |
| `docs/QA_Project_Interview_Guide_v3.2.docx` | Interview preparation |
| `docs/PORTFOLIO_REWORK_PLAN_v4.0.md` | Audit findings and rework plan |
| `docs/SRS_CHANGE_CONTROL_v4.0.md` | SRS scope and requirement-control corrections |
| `docs/STP_REVIEWED_v4.0.md` | Reconciled strategy, scope, controls and exit criteria |
| `docs/STD_REVIEWED_v4.0.md` | Test-case semantics, execution interpretation and design-quality corrections |
| `docs/TEST_SUMMARY_REVIEWED_v4.0.md` | Reconciled historical results and limitations |
| `test-artifacts/RECONCILIATION_v4.0.md` | Cross-artifact metric and evidence reconciliation |
| `test-artifacts/RTM.xlsx` | Requirement traceability workbook |
| `test-artifacts/Test_Cases.xlsx` | Test-case workbook |
| `test-artifacts/Scenario_Inventory.xlsx` | Scenario inventory |
| `test-artifacts/Risk_Register.xlsx` | Risk register |
| `test-artifacts/Execution_Defect_Evidence_Register.xlsx` | Exploratory log, defect and evidence register |
| `test-artifacts/Evidence_Quality_Register.xlsx` | Evidence classification and quality notes |
| `evidence/Evidence_Update_Index_2026-12-12.txt` | Descriptions of EVID-031–EVID-044 |
| `evidence/screenshots_2026-12-12/` | 14 included WebP screenshots |
| `reports/Nirvana_QA_Portfolio_Summary_v3.2.pdf` | Original concise portfolio summary |

## Traceability and quality interpretation

The RTM contains 60 requirement rows: 37 PASS, 8 FAIL, 11 NOT TESTED and 4 DEFERRED. These are requirement-level statuses, not test-case counts. A mapped PASS/FAIL applies only to the linked recorded check(s); it must not be generalized to untested options or the whole feature.

The SRS is a QA-authored, observation-based working baseline, not a client-approved specification. Requirements that depend on unclear product rules—especially phone-number formats and ambiguous catalogue combinations—must remain subject to clarification rather than tester-invented acceptance criteria.

## Publication checklist

- [ ] Review all included screenshots for personal, account or payment information.
- [ ] Confirm public redistribution rights for every screenshot and image.
- [ ] Complete final human review of evidence and supporting documents.
- [x] Reconcile historical execution counts and distinguish units of measurement.
- [x] State the partial evidence bundle and evidence limitations.
- [x] Preserve open defects and avoid unsupported fix/retest claims.

The project is organized for portfolio review, but the three manual publication checks above remain open. It must not be described as fully cleared for public redistribution until they are completed.

## 60-second interview summary

“I performed exploratory manual testing of an English-language desktop website. I retained 112 exploratory records and selected 80 completed checks for structured test documentation: 71 PASS and 9 FAIL. I documented six open defects and created an SRS, STP, STD, RTM, risk register, execution/evidence register and test summary. I distinguish exploratory records from the selected test-case subset and from requirement-level RTM statuses. I also distinguish screenshot evidence from verbal confirmation. Checkout testing stopped before order submission or payment, and I clearly state the limitations of the project.”
