# Nirvana Japanese SPA — Manual QA Portfolio

**Portfolio version:** v3.2 — Final documentation set (partial evidence bundle)  
**Phase:** 1 — English-language desktop website  
**Documentation status:** Finalized for portfolio review. The evidence bundle is partial: 14 of 44 indexed evidence files are physically included. This is a QA-authored portfolio and is not represented as approved by the website owner or product owner.  
**Test approach:** Exploratory manual testing, retrospective test-case structuring, defect reporting and traceability  
**Session / evidence update:** 12 December 2026

## Project overview

This portfolio documents exploratory manual QA of the public-facing Nirvana Japanese SPA website. The original execution log contains **112 exploratory records** (`EX-001`–`EX-112`). From those records, **80 completed checks with PASS or FAIL outcomes** were selected and structured as test cases. This is a retrospective documentation and traceability exercise, not a claim that a new formal test cycle was executed.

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

The 80-case result and the 112-record exploratory log are different views of the same historical work. The 80 selected cases were **not rerun** during documentation preparation. Do not interpret 71/80 as a fresh formal execution pass rate.

## What was covered

- Homepage and navigation
- Treatments and packages
- Gift Certificates, including 40-character recipient-name and 50-character greeting boundaries
- Cart add/update/remove and total calculations
- About Us and Photo Gallery
- Company Policy and selected footer/contact links
- Checkout required fields, basic input validation, consent controls and visible links before order submission

## Open defects

| Defect ID | Summary | Status |
|---|---|---|
| BUG-GC-001 | Greeting accepts more than 50 characters; remaining counter becomes negative | Open |
| BUG-GC-002 | Recipient name accepts more than the stated 40-character maximum | Open |
| BUG-PREM-001 | Premium Lotus “For One” option is disabled | Open |
| BUG-ABOUT-001 | Unexpected standalone “M” before “About us on TV” | Open |
| BUG-CHECK-001 | Phone field accepts arbitrary characters and one-digit input; acceptance criteria need clarification | Open |
| BUG-CHECK-002 | Privacy link opens the Company Policy destination | Open |

The 12-Dec-2026 evidence update adds 14 screenshot files (`EVID-031`–`EVID-044`) for the Greeting negative counter, Recipient name over-limit behavior, Premium Lotus option, Checkout Phone input and Company Policy destination. The register contains 44 evidence IDs (`EVID-001`–`EVID-044`), but only the 14 files from the 12-Dec update are physically included; earlier evidence IDs remain historical references in the registers and are not bundled here. For BUG-CHECK-002, screenshots show the Checkout links and destination page; the exact Privacy-click path remains supported by the tester's confirmation rather than a continuous click recording.

No defect is marked fixed. No fix-and-retest evidence is claimed.

## Repository structure

```text
.
├── README.md
├── DOCUMENT_STATUS.txt
├── docs/
│   ├── Nirvana_SRS_v3.2_Final.docx
│   ├── Nirvana_STP_v3.2_Final.docx
│   ├── Nirvana_STD_v3.1_80_Completed_Test_Cases.docx
│   ├── Nirvana_Test_Summary_Report_v3.1.docx
│   ├── QA_Project_Interview_Guide_v3.2.docx
│   └── PORTFOLIO_AUDIT_NOTES.md
├── test-artifacts/
│   ├── RTM.xlsx
│   ├── Test_Cases.xlsx
│   ├── Scenario_Inventory.xlsx
│   ├── Risk_Register.xlsx
│   ├── Execution_Defect_Evidence_Register.xlsx
│   └── Evidence_Quality_Register.xlsx
├── evidence/
│   ├── Evidence_Update_Index_2026-12-12.txt
│   └── screenshots_2026-12-12/
│       └── EVID-031 ... EVID-044 (.webp)
└── reports/
    └── Nirvana_QA_Portfolio_Summary_v3.2.pdf
```

## Test documentation

- `docs/Nirvana_SRS_v3.2_Final.docx` — observation-based requirements baseline
- `docs/Nirvana_STP_v3.2_Final.docx` — scope, strategy, environment, entry/exit criteria and safety boundaries
- `docs/Nirvana_STD_v3.1_80_Completed_Test_Cases.docx` — 80 selected completed checks
- `docs/Nirvana_Test_Summary_Report_v3.1.docx` — results, defects and limitations
- `docs/QA_Project_Interview_Guide_v3.2.docx` — interview preparation
- `test-artifacts/RTM.xlsx` — requirements traceability
- `test-artifacts/Test_Cases.xlsx` — test-case workbook
- `test-artifacts/Scenario_Inventory.xlsx` — scenario inventory
- `test-artifacts/Risk_Register.xlsx` — project risks
- `test-artifacts/Execution_Defect_Evidence_Register.xlsx` — 112 exploratory records, six defects and evidence inventory
- `test-artifacts/Evidence_Quality_Register.xlsx` — evidence classification and quality notes
- `evidence/screenshots_2026-12-12/` — 14 original screenshots from the 12-Dec evidence update
- `reports/Nirvana_QA_Portfolio_Summary_v3.2.pdf` — concise portfolio summary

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
- Hebrew/Russian localization, mobile/tablet, backend/API/database, third-party internals, payment and order completion are outside Phase 1.
- Regression testing was not performed.

## Limitations and quality notes

- Some outcomes are based on verbal confirmation rather than screenshots; these are labelled accordingly.
- Some catalog combinations were only partially checked.
- Exact browser/OS build and viewport were not consistently captured.
- The SRS is an observation-based portfolio baseline, not a client-approved specification.
- Phone-number acceptance criteria require product clarification.
- A PASS means the recorded check passed; it does not prove exhaustive feature coverage.

## 60-second interview summary

“I performed exploratory manual testing of an English-language desktop website. I retained 112 exploratory records, selected 80 completed checks and structured them into traceable test documentation. The selected set contains 71 PASS and 9 FAIL. I documented six open defects and prepared an SRS, test plan, test cases, RTM, risk register, execution/evidence register and test summary. I kept checkout testing safe and did not submit a real order or make a payment. I also distinguish screenshot evidence from verbal confirmation and clearly state the project limitations.”

## Publication readiness

<mark>Pending final content and authorization review before treating the evidence bundle as fully cleared for public release.</mark>

- [x] Document files and supporting artifacts are organized into dedicated folders.
- [x] Screenshot files are stored under `evidence/screenshots_2026-12-12/`, not in the repository root.
- [x] The README paths match the current repository layout.
- [ ] Inspect every included screenshot and displayed value to confirm the data is synthetic and contains no real personal, account or payment information.
- [ ] Confirm that the screenshots may be redistributed publicly; public accessibility of a website does not by itself establish permission to republish screenshots.
- [ ] Complete a final human review of the evidence and documents before presenting the evidence bundle as publication-cleared.

The repository structure and README were updated on 18 December 2026. The original test results, defect states and partial-evidence disclosure have been preserved. No additional test execution, defect retest or authorization has been claimed.
