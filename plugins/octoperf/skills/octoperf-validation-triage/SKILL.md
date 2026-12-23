---
name: octoperf-validation-triage
description: Use when an OctoPerf Virtual User validation run has produced many failing actions and the user needs to diagnose them efficiently without reading every single failure serially. Triggers on "the validation is red", "lots of errors after import", "VU validation failed, what's wrong", "triage these failures", "why is my virtual user failing". Groups failures by category, drills into one representative per group, and proposes the matching MCP-tool fix. Requires the OctoPerf MCP server.
---

# OctoPerf — Validation-failure triage

When a Virtual User validation finishes with many failing actions,
reading each failure detail one by one wastes context window and time.
This skill groups failures by **root cause**, drills into one
representative per group, and maps each group to the correct fix.

## When this applies

- A `validate_virtual_user` run finished with `finished=true` and at least one failing action.
- The user wants to know *what's wrong*, not just retry blindly.

## Steps

### 1. Get the failure index — no bodies yet

```
mcp__octoperf__get_virtual_user_validation_index(virtualUserId)
```

The index returns one entry per action with a validation run, in the order of
the Virtual User's tree — `actionId`, `name` (what the UI shows: the action's
name, or its URL when it has none), `path` (its containers, joined with `⫽`),
`label`, `success`/`total` counts, `successTimestamps` and `failedTimestamps`.
Present a row by its `name` — no need to read the tree with
`get_virtual_user`. The Virtual User's own entry comes first and a container's
follows its children's order: both sum the runs of what they hold and carry no
timestamps of their own. For triage, focus on the entries whose `failedTimestamps` is non-empty (the
actions that failed at least one run); entries with only `successTimestamps`
passed every run. **Do not fetch failure details yet** — the index alone is
usually enough to classify.

An entry whose `actionId` reads `<action id> - <label>` is a **sub-request** of
that action rather than an action of its own: a JMeter embedded resource, a K6
request inside its groups (`entry-action-id - checkout⫽GET /cart`), or a K6
`check()` inside its groups (`entry-action-id - checkout⫽check: cart not empty`),
failed on each run where the check was false — K6 fails no request on a failed
check, so this row is where it shows. They are listed
right after their action and named after it. `label`
carries the part after the separator and is empty for the action's own entry —
show the label when presenting the row, and pass the whole `actionId` back to
`get_validation_failure_detail` / `fetch_validation_http_body`, which is the key
they take.

(A `successTimestamps` entry is also a handle to read a *passing* run's
body: pass it to `fetch_validation_http_body` with
`kind=VALIDATION_RESPONSE` — e.g. to inspect what a Debug-style action
actually captured on a green run.)

OctoPerf's "KO" rule isn't just "non-2XX". A sample is KO when:

| Live response code | Recorded response code | Result                                                           |
|--------------------|------------------------|------------------------------------------------------------------|
| 2XX                | none                   | ✅ OK                                                             |
| 2XX                | 2XX                    | ✅ OK                                                             |
| 2XX                | 3XX                    | ❌ KO (recording expected a redirect, got a body — usually wrong) |
| 3XX                | 3XX                    | ✅ OK                                                             |
| 3XX                | 2XX                    | ❌ KO (recording expected a body, got a redirect)                 |
| Any 4XX / 5XX      | anything               | ❌ KO                                                             |
| Unknown code       | anything               | ❌ KO                                                             |
| Any code           | 4XX / 5XX / unknown    | ❌ KO (recording was already broken; re-record)                   |

This matters when classifying: a "successful" 200 against a recorded 302 is a
real bug, not a false positive — the VU is hitting a different code path than
when it was recorded.

**Caveat — ResponseAssertion overrides the matrix.** A `ResponseAssertion`
attached to the action can mark a sample KO even when the matrix above
says OK (e.g. status 200 against recorded 200, but the body contains
the assertion's pattern — typical for forms that re-render with an
error message on a 200). Check for assertions on the failing action
before assuming an HTTP-level mismatch. The assertion's `type` field
also controls scope:

- `REQUEST_ONLY` — only the parent sample is checked.
- `REQUEST_AND_SUBREQUESTS` — parent **and** embedded resources. Matters when `downloadResources=true`: a 404 on an embedded CSS can fail the parent.
- `SUBREQUESTS_ONLY` — only embedded resources.

### 1b. Partial failures (`success < total`)

[octoperf://skills/validation-triage/references/partial-failures](references/partial-failures.md)
read it when the index entry shows success < total: the action failed on some iterations only,
and the bad CSV row or the race is the cause to find first.

### 2. Group by category

Bucket the failing actions into a small number of categories. The
common ones:

| Category                  | Index signal                                                                                                                                      | Likely fix                                                                                                                                                                              |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Auth / state**          | 401, 403; "invalid token", "expired", "CSRF"                                                                                                      | Auto-correlation (separate skill)                                                                                                                                                       |
| **Variable / data**       | 400 with body validation errors; "field required", "invalid format"                                                                               | Edit / create variables; check CSV upload                                                                                                                                               |
| **HTTP server config**    | Connection timeout, DNS failure, SSL handshake error, wrong port                                                                                  | `update_http_server` (protocol, hostname, port, timeouts)                                                                                                                               |
| **Server-side 5xx**       | 500, 502, 503, 504                                                                                                                                | Not the VU's fault — surface to user; check target env                                                                                                                                  |
| **Body mismatch**         | 422; "schema mismatch", "unexpected field"                                                                                                        | Re-import (recording out of date) or edit action body                                                                                                                                   |
| **Assertion failure**     | Status 2XX/3XX matching recorded, but failure message quotes the assertion's pattern (often on a `ResponseAssertion` node attached to the action) | Read `validationResponse.body` to see the matched substring/regex. Either the response is genuinely wrong (fix the upstream cause) or the assertion's pattern is too strict (loosen it) |
| **Missing dependency**    | 404 on resources, signed URLs returning errors                                                                                                    | Run a correlation rule, or the resource genuinely doesn't exist                                                                                                                         |

A useful heuristic: if 80% of failures fall in one category, fix that
first and re-validate before investigating the rest. Most of the long
tail clears once the dominant root cause is resolved.

### 3. Confirm each category against one representative

For each group, pick the **first** failing action and fetch its detail:

```
mcp__octoperf__get_validation_failure_detail(virtualUserId, actionId)
```

The detail returns the HTTP entities (sent/received request and
response). `recordedRequest` and `recordedResponse` are **absent** when the
Virtual User was never recorded — a K6 or Playwright script, for instance: say
the action has no recorded baseline and read the validation pair on its own
instead of looking for a diff. The pair of a K6 check names the check, not the
value it read: method `CHECK`, the check's name as its path, a body
`check failed: <name>` against `Unknown Status` (`check passed: <name>` against
`OK` on a passing run). To see what the check read, open the request of the same
group listed next to it, with `fetch_validation_http_body` and
`kind=VALIDATION_RESPONSE` on the same run. For very large bodies, you can pull a single one with
`mcp__octoperf__fetch_validation_http_body(...)`. Its `kind` parameter
(`RECORDED_REQUEST` / `RECORDED_RESPONSE` / `VALIDATION_REQUEST` /
`VALIDATION_RESPONSE`) lets you isolate the recorded-vs-replay diff
side-by-side — useful when the request/response is several MB and a
single side fits in your context but not both.

Read each detail with a specific question in mind based on the
category:

- **Auth/state:** is there a token in the *previous* response that should have been re-sent here? → Auto-correlation skill.
- **Variable/data:** does the request body contain a literal value that should be a `${variable}` reference? → `list_variables` → `create_*_variable` → re-import or edit.
- **HTTP server config:** is the request reaching the server at all? Timing out? Hitting the wrong host? → `list_http_servers_by_project` → `update_http_server`.
- **Body mismatch:** does the recorded request body match what the API actually expects today? If not, the recording is stale.
- **Assertion failure:** is the matched pattern (e.g. `"Signon failed"` substring) a symptom of an upstream wrongness (auth failed, validation error re-rendered in the page) or an overly-strict assertion? Fix the upstream cause first; loosen the assertion's pattern only if the response is genuinely correct.
- **Missing dependency:** is the requested resource (`/api/orders/12345`) one that the recording created earlier, but whose id is now stale? → correlation, or use a CSV variable.

### 3b. Inspect live variable state with a DebugAction

[octoperf://skills/validation-triage/references/debug-action](references/debug-action.md)
read it when the category is Auth/state or Variable/data, to see the value a variable held at one
point of the flow, before you patch an extractor or a correlation rule.

### 4. Apply ONE fix, then re-validate

Resist the urge to fix three things at once. Apply the fix that should
clear the largest category, then:

```
mcp__octoperf__validate_virtual_user(projectId, virtualUserId)  # providerId/location only until a validation run has saved them
mcp__octoperf__get_virtual_user_validation(projectId, virtualUserId)  # poll — see octoperf-async-polling
```

Re-fetch the failure index. Verify:

- **Cleared:** the target category is gone. Move on to the next.
- **Reduced:** some failures of the same category cleared, others didn't. The fix was partial — refine it (e.g. add a more specific correlation rule).
- **Unchanged or worse:** the fix was wrong; revert it (`update_*` or `delete_*`) before trying another.

### 5. Engine-level failure (no index, no HTTP entities)

[octoperf://skills/validation-triage/references/engine-level-failures](references/engine-level-failures.md)
read it when the index reads total: 0 on every entry but the run failed or aborted: the engine
crashed, and its logs say why.

### 5b. Reproduce it locally

[octoperf://skills/validation-triage/references/engine-level-failures](references/engine-level-failures.md)
read it to reproduce the failure on your own machine, in seconds, before the fix goes to the
Virtual User.

### 6. Stop conditions

Stop and surface to the user when:

- Zero failures → VU is ready. Offer to `run_scenario`.
- All remaining failures are 5xx → it's the target environment, not the VU. Hand back with the list.
- After two rounds of fixes the failure count plateaus → there's a structural issue (wrong recording, target API changed, …). Hand back with the diagnosis.

## Sanity-check output reference

[octoperf://skills/validation-triage/references/sanity-check-output](references/sanity-check-output.md)
read it when sanity_check_virtual_user returns an entry, to map its level and message to the
fix that clears it, before the first validation run.

## Anti-patterns

- **Don't fetch failure details for every action.** The index is enough to classify; details are for confirmation, not bulk inspection.
- **Don't `run_scenario` to debug.** Validation is the right tool — it's cheap, captures full HTTP. A load test gives you metrics, not bodies.
- **Don't sanity-check after validating.** `sanity_check_virtual_user` is a static check; run it *before* the first validation run, not after. If it would have caught the issue, you wasted a validation cycle.
- **Don't edit the VU silently.** Summarize what fix you're about to apply and confirm with the user before any `delete_*` or destructive change. For irreversible tree edits (`patch_virtual_user`, applying correlations), snapshot first with `backup_virtual_user(virtualUserId, label="pre-triage")` — there's no VU versioning to undo a bad patch.
- **Don't omit `enabled` when adding an action.** When a `patch_virtual_user` op *adds* a node to `children`, every boolean defaults to `false` if absent — so an action added without `"enabled": true` is created **disabled** and silently does nothing at run time, with no validation error. Always set `"enabled": true` explicitly on inserted actions. The JSON field is `enabled`, **not** `isEnabled`.

## See also

- `octoperf-auto-correlation` — for the "auth / state" category.
- `octoperf-scenario-diagnosis` — for diagnosing problems that appear under load but not in validation.
- `octoperf-async-polling` — sleep cadence and terminal conditions for `get_virtual_user_validation` / `get_bench_result`.
