---
name: octoperf-scenario-diagnosis/references/run-did-not-start
description: Read when a run may never have started, its bench result in state ERROR or the scenario refused at launch, before you read any of its metrics.
---

# 0. Did the run even start?

Before reading metrics, confirm the run actually produced samples.
`run_scenario` can fail **before** any HTTP traffic is generated —
infrastructure error, no matching plan, deserialisation issue,
configuration rejected. A diagnosis built on metrics from a run that
never started will mislead the user.

```
mcp__octoperf__get_bench_result(benchResultId)
```

The exhaustive state machine is `CREATED → PENDING → SCALING →
PREPARING → INITIALIZING → (ERROR | RUNNING) → (FINISHED | ABORTED)`.
Any other label is a transport / UI artefact.

- `state = FINISHED` → proceed to step 1, *Read global metrics first*, of the
  scenario-diagnosis skill.
- `state = ABORTED` → either manual stop or stall-abort; jump to
  the jmeter.log signature catalogue, in the jmeter-log-signatures reference.
- `state = ERROR` → the run errored during provisioning or startup,
  no samples to read. Pull the orchestration logs:

  ```
  mcp__octoperf__list_bench_docker_logs(benchResultId)
  ```

  Common ERROR-state causes:

  - *Scenario refused* → `run_scenario` answered `Scenario cannot run: …`
    and no run was created: the sanity check found an ERROR.
    `sanity_check_scenario(scenarioId)` lists every issue with the
    user profile to fix.
  - *No matching plan / capacity exhausted* → run pre-flight on the
    scenario to see why: `get_scenario_matching_plans(scenarioId)`
    (empty result) + `list_active_subscriptions()` (lists caps).
    The binding cap is usually `maxRealBrowserUsers=0` on basic
    plans rejecting a Playwright UserProfile, or
    `maxProfilesPerScenario` rejecting a multi-VU hybrid.
  - *Image pull / provider not available* → docker log surfaces it.
  - *Validation pre-flight failed* (some on-prem setups force a
    sanity check before run) → handle as a validation issue, hand
    off to `octoperf-validation-triage`.
