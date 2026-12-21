# Test Summary Report — Reviewed v4.0

**Project:** Nirvana Japanese SPA Website  
**Scope:** Phase 1 — English desktop  
**Review date:** 21 December 2026  
**Report type:** Reconciliation of historical exploratory and selected-check results

## 1. Executive summary

The source project retains 112 exploratory records. From these, 80 completed PASS/FAIL checks were selected and structured as test cases. The selected subset contains 71 PASS and 9 FAIL. Six confirmed defects remain open. The v4.0 review reconciles documentation and does not represent a new execution or retest.

## 2. Exploratory record outcomes

| Exploratory status | Count |
|---|---:|
| PASS | 90 |
| FAIL | 9 |
| PARTIAL | 5 |
| BLOCKED | 1 |
| NOT TESTED | 1 |
| OBSERVATION | 6 |
| **Total** | **112** |

These counts describe the exploratory log only.

## 3. Selected completed check outcomes

| Selected check status | Count |
|---|---:|
| PASS | 71 |
| FAIL | 9 |
| **Total** | **80** |

The 80 checks were selected from the 112 exploratory records. They were not rerun during documentation preparation. This is not a new formal test cycle and not an overall website pass rate.

## 4. Requirement traceability

| RTM status | Requirement rows |
|---|---:|
| PASS | 37 |
| FAIL | 8 |
| NOT TESTED | 11 |
| DEFERRED | 4 |
| **Total** | **60** |

RTM counts are requirement-row statuses. They are not directly comparable to the 80 selected checks or 112 exploratory records.

## 5. Defects

Six confirmed defects remain open:
- BUG-GC-001 — Greeting accepts more than 50 characters; counter becomes negative.
- BUG-GC-002 — Recipient name accepts more than 40 characters.
- BUG-PREM-001 — Premium Lotus “For One” option is disabled.
- BUG-ABOUT-001 — Unexpected standalone “M” before “About us on TV”.
- BUG-CHECK-001 — Phone accepts arbitrary characters and a one-digit value; product rules require clarification.
- BUG-CHECK-002 — Privacy link opens Company Policy destination.

No defect is represented as fixed. No fix-and-retest evidence is claimed.

## 6. Evidence

The registers index 44 evidence IDs (EVID-001–EVID-044). The repository includes 14 screenshot files (EVID-031–EVID-044). The earlier 30 IDs remain historical references and are not included as screenshot files in this repository.

Some outcomes rely on verbal tester confirmation. These are labelled as such. For BUG-CHECK-002, screenshots identify the destination but do not independently prove the exact click path.

## 7. Scope limitations

- English desktop only for Phase 1.
- Hebrew/Russian localization verification deferred to Phase 2.
- No mobile/tablet or regression testing.
- No backend/API/database or third-party internals.
- Checkout checks stopped before order submission and payment.
- Exact OS/browser versions and viewport were not consistently recorded.
- Some catalogue combinations remain partially checked or require clarification.

## 8. Conclusion

The portfolio demonstrates structured exploratory testing, test-case selection, defect documentation and traceability. It also has known limitations: partial evidence packaging, open defects, unresolved clarifications and incomplete environment metadata. It should be presented as a transparent QA portfolio exercise, not as proof that the website is defect-free or production-ready.
