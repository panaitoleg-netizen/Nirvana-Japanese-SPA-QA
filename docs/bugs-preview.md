# Defect preview — BUG-GC-001

## Title
Gift Certificate greeting field accepts more than 50 characters and displays a negative remaining-character count.

| Field | Value |
|---|---|
| Defect ID | BUG-GC-001 |
| Area | Gift Certificates — greeting input |
| Status | Open (historical record; no fix/retest claimed) |
| Severity / Priority | Medium / High (as recorded in the defect register) |
| Evidence | [EVID-044 — BUG-GC-001 screenshot](../evidence/screenshots_2026-12-12/EVID-044_BUG-GC-001.webp) |

## Preconditions
- Open the Gift Certificates flow on the English-language desktop website.
- Navigate to the greeting input step.
- Use synthetic test content only.

## Steps to reproduce
1. Focus the greeting text field.
2. Enter text up to the stated 50-character maximum.
3. Continue entering characters beyond 50.
4. Observe the entered value and remaining-character counter.

## Actual result
The field accepts more than 50 characters and the remaining-character counter becomes negative.

## Expected result
The field should enforce the stated 50-character limit, prevent additional input beyond the maximum, and never display a negative remaining-character count.

## Impact
The interface does not enforce its displayed input constraint. Users can enter over-limit greeting text and receive misleading counter feedback.

## Evidence and limitations
- The linked screenshot is the existing repository evidence file EVID-044.
- This is a historical defect record, not a fresh reproduction during the v4.0 documentation update.
- The defect remains open. No fix, retest or closure is claimed.
- Only synthetic test data should be used in any further reproduction.
