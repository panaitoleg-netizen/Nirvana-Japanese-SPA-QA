# Software Test Design Specification — Reviewed v4.0

## 1. Test design basis

The source STD contains 80 completed test-case records selected from the existing exploratory execution log EX-001–EX-112. Each selected test case retains its source EX identifier, actual result, historical PASS/FAIL outcome and evidence/source note.

Selection rule: only source records with PASS or FAIL outcomes were selected. PARTIAL, BLOCKED, NOT TESTED and OBSERVATION records were not included in the 80-case subset.

## 2. Historical outcome summary

| Outcome | Count |
|---|---:|
| PASS | 71 |
| FAIL | 9 |
| Total selected checks | 80 |

These are historical outcomes transcribed from source exploratory records. They were not rerun during documentation preparation. They must not be described as results of a new formal execution cycle.

## 3. Required test-case fields

The workbook should preserve these fields for every TC:
- TC ID and source EX ID
- Module
- Test case title/action
- Preconditions
- Steps
- Synthetic test data
- Expected result
- Actual result
- Historical status
- Evidence/source notes
- Limitations

## 4. Design-quality corrections

The source test cases sometimes use generic preconditions such as “use the page/state described in the test action.” This is insufficient for independent reproduction. Where source information supports it, future revisions should state:
- Exact page/URL and starting state
- Whether the basket must be empty or contain a specific item
- Exact option/value and test data
- Ordered, atomic steps
- Observable expected result
- Evidence reference and evidence type

Do not invent missing starting states or values. Mark them “not recorded in source” and capture them during a future controlled run.

## 5. Expected-result quality

- Keep expected results observable and testable.
- Separate UI display requirements from business-rule assumptions.
- For phone validation, do not assume a national format or minimum length without an approved requirement.
- For catalogue prices/options, use only confirmed baseline values; ambiguous values remain clarification items.
- A single test case that checks several unrelated assertions should be split in a future test-design revision, but historical execution outcomes must remain traceable.

## 6. Defect links

The selected failed checks include observations associated with the open defects. BUG-PREM-001 is retained in the defect register but is not part of the 80-case selected subset. Multiple failed checks may support one defect; nine FAIL checks do not imply nine unique defects.

## 7. Execution semantics

Historical PASS/FAIL means the source exploratory check was reported as completed with that outcome. It does not mean the test case was independently rerun using the final written steps. Future formal execution must use a separate run identifier and record a fresh status; do not overwrite historical results.
