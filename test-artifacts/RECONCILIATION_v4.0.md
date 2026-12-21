# Cross-artifact reconciliation — v4.0

## Canonical metrics

| Metric | Canonical value | Unit / source |
|---|---:|---|
| Exploratory records | 112 | EX-001–EX-112 |
| Exploratory PASS | 90 | Execution log |
| Exploratory FAIL | 9 | Execution log |
| Exploratory PARTIAL | 5 | Execution log |
| Exploratory BLOCKED | 1 | Execution log |
| Exploratory NOT TESTED | 1 | Execution log |
| Exploratory OBSERVATION | 6 | Execution log |
| Selected completed checks | 80 | Test-case subset |
| Selected PASS | 71 | Test-case subset |
| Selected FAIL | 9 | Test-case subset |
| Confirmed open defects | 6 | Defect register |
| RTM requirement rows | 60 | RTM |
| RTM PASS / FAIL / NOT TESTED / DEFERRED | 37 / 8 / 11 / 4 | Requirement-row statuses |
| Indexed evidence IDs | 44 | EVID-001–EVID-044 |
| Screenshot files included | 14 | EVID-031–EVID-044 |

## Reconciliation rules

1. Never add 112 exploratory records to 80 selected checks; the 80 are selected from the 112.
2. Never compare RTM status counts directly to test-case status counts; their units differ.
3. Nine failed selected checks do not imply nine unique defects. Multiple checks can relate to one defect.
4. BUG-PREM-001 is in the defect register but is not part of the 80-case selected subset.
5. The evidence register indexes 44 IDs, but only 14 image files are included. Do not claim a complete evidence bundle.
6. Some evidence is verbal confirmation. Do not label it screenshot evidence.
7. BUG-CHECK-002 destination screenshots do not independently establish the exact click path.
8. Historical selected-check outcomes were not rerun during v4.0. No new test execution or defect retest is claimed.
9. The RTM statuses apply only to directly mapped evidence and must not be generalized to untested variants.
10. Exact OS/browser builds and viewport were not consistently captured; do not invent them.

## Known documentation corrections

- Normalize SRS requirement-group numbering for navigation without changing requirement IDs.
- Remove the misleading implication that the 80 selected historical checks were freshly executed in a formal cycle.
- Keep Phase 1 English-only scope distinct from deferred Hebrew/Russian localization requirements.
- Align Test Summary Report evidence count with the current 44-ID index and 14-file repository bundle.
- Keep the three publication checks open: synthetic-data privacy review, redistribution-rights review and final human evidence review.
