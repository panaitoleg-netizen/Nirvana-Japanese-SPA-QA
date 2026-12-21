# SRS Change Control — v4.0

**Project:** Nirvana Japanese SPA — Phase 1 (English desktop)  
**Document type:** Review addendum to the existing SRS v3.2  
**Status:** QA-authored working baseline; not client/product-owner approved.

## 1. Purpose and authority

The source SRS v3.2 remains the requirements baseline for this portfolio. It defines observable user-facing behavior from the reviewed website and does not claim access to backend or third-party internals. This addendum corrects document-control, scope and traceability interpretation; it does not silently change product requirements.

## 2. Scope boundary

Phase 1 includes English desktop pages and visible interactions: homepage/navigation, catalogue, Gift Certificates, About Us, Photo Gallery, Company Policy, footer/contact content, safe basket operations and Checkout checks before order submission.

Explicitly excluded from Phase 1: Hebrew/Russian localization verification, mobile/tablet, regression, backend/API/database, third-party internals, order submission, payment, purchase confirmation, card entry, authorization, real transactions and iCount.

## 3. Requirement groups retained

The baseline contains the following 60 requirement rows. IDs and requirement intent remain in the source SRS and RTM; the group numbering below is normalized for navigation only.

| Normalized group | Requirement family | Count |
|---|---|---:|
| 1 | Shared UI (UI-001–UI-006) | 6 |
| 2 | Homepage (FR-HOME-001–003) | 3 |
| 3 | Catalogue (FR-CAT-001–009) | 9 |
| 4 | Gift Certificates (FR-GIFT-001–006) | 6 |
| 5 | About Us (FR-ABOUT-001–003) | 3 |
| 6 | Photo Gallery (FR-GAL-001–003) | 3 |
| 7 | Company Policy (FR-POL-001–003) | 3 |
| 8 | Basket (FR-CART-001–004) | 4 |
| 9 | Language behavior (FR-LANG-001–003) | 3 |
| 10 | Footer/contact (FR-FOOT-001–004) | 4 |
| 11 | Non-functional UI/browser/navigation/localization/robustness | 7 |
| 12 | Checkout (FR-CHECK-001–009) | 9 |
| **Total** | | **60** |

The source document labels the Checkout group as “Requirement Group 15” and later appends sections numbered 10 and 11 after section 7. The normalized sequence above is an editorial navigation correction; it does not renumber requirement IDs.

## 4. Clarification rules

- Do not invent phone-number acceptance rules. BUG-CHECK-001 remains linked to observed invalid-input acceptance; exact valid formats and minimum/maximum rules require product-owner confirmation.
- Do not invent catalogue price or option behavior where the original record is ambiguous. Keep unresolved catalogue questions in the clarification register.
- Treat Hebrew/Russian language requirements as deferred Phase 2 verification, not as completed Phase 1 coverage.
- A requirement-level PASS/FAIL is limited to the specific linked evidence. It is not proof of exhaustive verification of all possible options.

## 5. Traceability snapshot

The RTM contains 60 rows: 37 PASS, 8 FAIL, 11 NOT TESTED and 4 DEFERRED. These counts are requirement-row statuses. They are not the 80 selected check results.

## 6. Document control

- Source baseline: SRS v3.2, 12 December 2026.
- Rework addendum: v4.0, 21 December 2026.
- Change type: clarification and consistency control; no new website execution.
- Approval: no client/product-owner approval is represented.
