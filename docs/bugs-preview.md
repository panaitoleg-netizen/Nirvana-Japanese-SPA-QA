# Defect preview — BUG-GC-001

## Title
Gift Certificate greeting field accepts more than 50 characters and displays a negative remaining-character count.

| Field | Value |
|---|---|
| Defect ID | BUG-GC-001 |
| Area | Gift Certificates — greeting input |
| Status | Open (historical record; no fix/retest claimed) |
| Severity / Priority | Medium / High (as recorded in the source defect register) |
| Evidence | See the [evidence update index](../evidence/Evidence_Update_Index_2026-12-12.txt); screenshot files EVID-031–EVID-044 are in the [evidence folder](../evidence/screenshots_2026-12-12/). The index must be consulted to identify which screenshot supports this specific defect. |

## Preconditions
- Open the Gift Certificates flow on the English-language desktop website.
- Navigate to the greeting input step.
- Use synthetic test content only.

## Reproduction steps
1. Focus the greeting text field.
2. Enter text up to the stated 50-character maximum.
3. Continue entering characters beyond 50.
4. Observe the field value and remaining-character counter.

## Actual result
The field accepts more than 50 characters and the remaining-character counter becomes negative.

## Expected result
The field should enforce the stated 50-character limit, prevent additional input beyond the maximum, and never display a negative remaining-character count.

## Impact
The UI does not enforce its displayed input constraint. Users can enter over-limit greeting text, and the counter gives misleading feedback.

## Notes and evidence discipline
- This preview reflects the historical defect register; it is not a fresh reproduction performed during the v4.0 documentation update.
- The defect remains open. No fix, retest or closure is claimed.
- The exact screenshot-to-defect mapping must be taken from the evidence index. The presence of screenshots EVID-031–EVID-044 does not by itself prove that every screenshot depicts this defect.
- Use only synthetic data. Do not place real names, contact details or payment information in screenshots.
