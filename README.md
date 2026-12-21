# Nirvana Japanese SPA — Manual QA Portfolio

**Portfolio version:** v4.0 — documentation consistency update  
**Phase 1 scope:** English-language desktop website only  
**Recorded test environment:** macOS / Google Chrome; exact browser/OS builds and viewport were not consistently recorded  
**Test approach:** Exploratory manual testing, retrospective test-case structuring, defect reporting and traceability

## Project overview

This portfolio documents exploratory manual QA of the public-facing Nirvana Japanese SPA website. The original execution log contains **112 exploratory records** (EX-001–EX-112). From those records, **80 completed checks with PASS or FAIL outcomes** were selected and structured as test cases. This is a retrospective documentation and traceability exercise.

### Recorded results

| Measure | Result |
|---|---:|
| Exploratory execution records | 112 |
| Selected completed checks structured as test cases | 80 |
| PASS among selected checks | 71 |
| FAIL among selected checks | 9 |
| Confirmed open defects | 6 |
| Evidence IDs in the register | 44 |
| Screenshot files physically included | 14 (EVID-031–EVID-044) |

The 80 selected checks are a curated subset of the exploratory records, not a new formal test cycle. They were not rerun during documentation preparation, so 71/80 must not be interpreted as a fresh formal execution pass rate.

## What was covered

- Homepage and navigation
- Treatments and packages
- Gift Certificates, including 40-character recipient-name and 50-character greeting boundaries
- Cart add/update/remove and total calculations
- About Us and Photo Gallery
- Company Policy and selected footer/contact links
- Checkout required fields, basic input validation, consent controls and visible links before order submission

## Open defects

**Quick defect previews:** [BUG-GC-001 — greeting input exceeds 50 characters](docs/bugs-preview.md), with [direct screenshot evidence](evidence/screenshots_2026-12-12/EVID-044_BUG-GC-001.webp); and [BUG-CHECK-001 — checkout phone validation and requirements analysis](docs/BUG-CHECK-001-analysis-preview.md), which distinguishes observed behaviour from acceptance criteria that still need product clarification.

| Defect ID | Summary | Status |
|---|---|---|
| BUG-GC-001 | Greeting accepts more than 50 characters; remaining counter becomes negative | Open |
| BUG-GC-002 | Recipient name accepts more than the stated 40-character maximum | Open |
| BUG-PREM-001 | Premium Lotus “For One” option is disabled | Open |
| BUG-ABOUT-001 | Unexpected standalone “M” before “About us on TV” | Open |
| BUG-CHECK-001 | Phone field accepts arbitrary characters and one-digit input; acceptance criteria need clarification | Open |
| [BUG-CHECK-002](evidence/screenshots_2026-12-12/EVID-043_BUG-CHECK-002_Company-Policy-destination.webp) | Privacy link opens the Company Policy destination; destination is evidenced, but the exact click path is tester-reported | Open |

The 12-Dec-2026 evidence update adds 14 screenshot files (EVID-031–EVID-044) covering the Greeting counter, Recipient name boundary, Premium Lotus option, Checkout Phone input and Company Policy destination. The evidence register indexes 44 IDs (EVID-001–EVID-044), but only the 14 files from the 12-Dec update are included. Earlier IDs remain historical references in the registers and are not bundled here. For BUG-CHECK-002, screenshots show the Checkout links and destination page; the exact Privacy-click path remains supported by tester confirmation rather than a continuous click recording.

No defect is marked fixed. No fix-and-retest evidence is claimed.

## Repository structure

```text
.
├── README.md
├── DOCUMENT_STATUS.txt
├── docs/
├── test-artifacts/
├── evidence/
│   ├── Evidence_Update_Index_2026-12-12.txt
│   └── screenshots_2026-12-12/
│       └── EVID-031 ... EVID-044 (.webp)
└── reports/
    └── Nirvana_QA_Portfolio_Summary_v3.2.pdf
```

## Test documentation

- docs/Nirvana_SRS_v3.2_Final.docx — observation-based requirements baseline
- docs/Nirvana_STP_v3.2_Final.docx — scope, strategy, environment, entry/exit criteria and safety boundaries
- docs/Nirvana_STD_v3.1_80_Completed_Test_Cases.docx — 80 selected completed checks
- docs/Nirvana_Test_Summary_Report_v3.1.docx — results, defects and limitations
- docs/QA_Project_Interview_Guide_v3.2.docx — interview preparation
- docs/PORTFOLIO_AUDIT_NOTES.md — packaging and consistency notes
- test-artifacts/RTM.xlsx — requirements traceability
- test-artifacts/Test_Cases.xlsx — test-case workbook
- test-artifacts/Scenario_Inventory.xlsx — scenario inventory
- test-artifacts/Risk_Register.xlsx — project risks
- test-artifacts/Execution_Defect_Evidence_Register.xlsx — 112 exploratory records, six defects and evidence inventory
- test-artifacts/Evidence_Quality_Register.xlsx — evidence classification and quality notes
- evidence/screenshots_2026-12-12/ — 14 original screenshots from the 12-Dec evidence update
- reports/Nirvana_QA_Portfolio_Summary_v3.2.pdf — concise portfolio summary

## Traceability status

The RTM contains 60 baseline requirement rows:

| RTM status | Count |
|---|---:|
| PASS | 37 |
| FAIL | 8 |
| NOT TESTED | 11 |
| DEFERRED | 4 |

These are requirement-row counts, not test-case counts. A requirement may map to several checks. Status applies only to the directly linked recorded evidence.

## Scope and safety

- English desktop website, based on the recorded macOS / Google Chrome context.
- Test documentation states that synthetic test data was used.
- Checkout testing stopped before order submission and payment.
- No real personal data, card data, purchase or transaction was used.
- Hebrew/Russian localization was not tested in Phase 1; mobile/tablet, backend/API/database, third-party internals, payment and order completion were also outside scope.
- Regression testing was not performed.

## Limitations and quality notes

- Some outcomes are based on verbal confirmation rather than screenshots; these are labelled accordingly.
- Some catalog combinations were only partially checked.
- Exact browser/OS build and viewport were not consistently captured.
- The SRS is an observation-based portfolio baseline, not a client-approved specification.
- Phone-number acceptance criteria require product clarification.
- A PASS means the recorded check passed; it does not prove exhaustive feature coverage.

## 60-second interview summary

> "I did exploratory manual testing on the English desktop version of Nirvana Japanese SPA using macOS and Chrome. Out of 112 exploratory notes, I picked 80 completed checks (71 PASS, 9 FAIL) and organized them into an SRS, test plan, test cases, RTM, risk register, evidence log, and summary report. I logged six open defects — from a 50-character greeting limit bug with [a screenshot](https://github.com/panaitoleg-netizen/Nirvana-Japanese-SPA-QA/blob/main/evidence/screenshots_2026-12-12/EVID-044_BUG-GC-001.webp) to checkout phone validation where requirements still need clarification. I didn't submit real orders or payments, used synthetic test data, and kept screenshot evidence separate from verbal confirmation."

## Publication note

> Working portfolio draft. Only 14 of 44 indexed screenshots (`EVID-031`–`EVID-044`) are included here, using synthetic test data. I haven't done a formal privacy or screenshot-licensing sign-off, so treat this bundle as an in-progress review set.

This portfolio is prepared for review. The evidence bundle is partial (14 screenshot files from 44 indexed evidence IDs). The repository does not claim formal approval of screenshot redistribution rights or a completed manual privacy review. Only synthetic test data is intended; reviewers should not infer that publication clearance has been independently certified.
