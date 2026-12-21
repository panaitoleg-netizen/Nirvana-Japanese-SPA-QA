# Software Test Plan — Reviewed v4.0

## 1. Purpose

This plan governs the documentation and interpretation of the historical Nirvana manual QA work. The v4.0 activity is a portfolio consistency review, not a new test cycle.

## 2. Scope

**In scope:** English desktop public website; homepage/navigation; catalogue; Gift Certificates; About Us; Photo Gallery; Company Policy; footer/contact information; safe basket operations; Checkout fields, client-side validation, consent controls and visible links before submission.

**Out of scope:** Hebrew/Russian localization verification (Phase 2); mobile/tablet; regression; backend/API/database; third-party internals; order submission; payment; purchase confirmation; payment-card entry; payment authorization; real transactions; iCount.

## 3. Test approach

Historical work used risk-based exploratory manual testing and covered functional behavior, UI, navigation, boundaries, negative inputs, calculations and usability.

The source execution log contains 112 exploratory records. A curated subset of 80 completed PASS/FAIL checks was structured as test cases. The 80 cases are historical completed checks, not a newly run formal test cycle. The documentation update did not rerun the cases.

## 4. Environment and data

Historical environment context: macOS desktop / Google Chrome. Exact OS/browser versions, viewport and some run metadata were not consistently recorded. Do not backfill them from assumptions. Future controlled execution must record:
- OS name and exact version/build
- Browser name and exact version
- Viewport dimensions and zoom
- URL and date/time
- Test data and starting application state
- Tester and evidence reference

Use synthetic values only. Never enter real personal or payment information.

## 5. Safety controls

- Stop before order submission, purchase confirmation or payment.
- Do not enter payment-card data or initiate a real transaction.
- Do not send WhatsApp messages or place calls when validating contact links.
- Use only synthetic names, email addresses and dummy phone values.
- Do not mark a defect fixed without a separate retest record.

## 6. Entry criteria for future follow-up

- The English site is accessible in desktop Chrome.
- The approved scope and safe interaction boundary are understood.
- Current SRS, STD and RTM versions are identified.
- Synthetic test data and evidence capture are ready.
- The exact test case and expected result are sufficiently clear.

## 7. Exit criteria for a future controlled cycle

- Every in-scope case has a recorded formal execution status or documented blocker.
- Actual results and evidence are linked to executed cases.
- Defects are recorded with reproducible steps, actual/expected results, severity, priority and status.
- Unclear business rules are raised as clarifications.
- Results and limitations are summarized without conflating test cases, exploratory records and requirements.

These exit criteria are not asserted as achieved by the v4.0 documentation review.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Unclear phone and catalogue rules | Raise clarification; do not invent expected behavior |
| Verbal-only evidence | Label as verbal; obtain direct evidence during future controlled execution |
| Partial screenshot bundle | Disclose missing artifacts; do not imply all indexed evidence is attached |
| Checkout could create a real order | Stop before submission and payment |
| Environment metadata missing | State as not recorded; capture prospectively |
| External services change independently | Limit conclusions to visible user-facing behavior |

## 9. Defect management

Six defects remain open: BUG-GC-001, BUG-GC-002, BUG-PREM-001, BUG-ABOUT-001, BUG-CHECK-001 and BUG-CHECK-002. Severity/priority values remain provisional where indicated by the source register. No fix or retest is claimed.

## 10. Deliverables

SRS, STP, STD, RTM, Test Cases workbook, Scenario Inventory, Risk Register, Execution/Defect/Evidence Register, Evidence Quality Register, Test Summary Report, interview guide and evidence screenshots.

## 11. Approval

This is a QA-authored portfolio artifact. No client or product-owner approval is represented.
