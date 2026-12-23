---
name: octoperf-validation-triage/references/partial-failures
description: Read when a validation index entry shows success < total, so the action failed on some iterations only, to find the bad CSV row or the race before any correlation.
---

# 1b. Partial failures (`success < total`)

When the index entry shows `success < total` (e.g.
`{"success": 2, "total": 3, "failedTimestamps": [...]}`), the action
failed on **some iterations** but passed on others. Common patterns:

- **Bad row in a CSVVariable** — one iteration picks a row that
  doesn't pass server-side validation (e.g. a wrong-password row,
  a malformed account id, a stale token). Cheapest possible fix:
  edit the CSV. Investigate this **before** correlation when the VU
  uses a `CSVVariable`.
- **Race condition** — uncommon in 1-user validation but possible if
  the VU has internal `LoopContainerAction` or shared variables.
- **CSV exhausted with EOF = StopVU** — iterations past the CSV length
  never run; not strictly a failure but `success < total` reflects it.

`failedTimestamps` lists every failed iteration's epoch-ms. Pass the
**exact** timestamp to `get_validation_failure_detail` to pin the
failing iteration instead of getting a random one — critical when
debugging CSV-driven flakiness so you see the bad row, not a good one.
