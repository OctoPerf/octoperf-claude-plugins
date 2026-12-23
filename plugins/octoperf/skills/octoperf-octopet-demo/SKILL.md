---
name: octoperf-octopet-demo
description: Use when the user wants a demo of the full OctoPerf loop, or a failing system to diagnose, on OctoPet, the public demo shop at https://pet.octoperf.com. Walks the loop from its sample Virtual User through a one-generator scenario and a run on the path that fails on purpose, to the SLA alarms, the errors, the signature of each failure and the switch back to the healthy path. Triggers on "demo", "OctoPet", "show me the loop", "a failing shop to diagnose". Requires the OctoPerf MCP server; the run spends credits, so the playbook asks for a go first.
---

# OctoPerf — The OctoPet demo: the full loop on a shop that fails on purpose

OctoPet (https://pet.octoperf.com) is OctoPerf's public demo shop. Its path prefix picks how it
behaves, and the sample's `OCTOPET_MODE` variable is that prefix:

| `OCTOPET_MODE` | What the shop serves |
|---|---|
| `fixed` | healthy: every request succeeds |
| `shop-3` | every failure in turn: each one runs for one second in ten, and the next such second belongs to the next failure |
| `shop-1` | that failure only, for the whole run: a payment provider called with no time limit (slow payment) |
| `shop-2` | that failure only, for the whole run: a product page that fails when an outside reviews service does (server errors) |
| `shop-4` | that failure only, for the whole run: a filter that allows each client address only a few requests a second (rate limit) |
| `shop-5` | that failure only, for the whole run: category and search pages whose sales count reads every past order, slower as orders pile up (slow search) |
| `shop-6` | that failure only, for the whole run: pages of full-size camera photos and a banner that pushes the content down (heavy pages) |
| `shop-7` | that failure only, for the whole run: a checkout that keeps its database connection while it waits for the payment (slow pool) |
| `shop-8` | that failure only, for the whole run: a product view that throws a JavaScript error when the reviews give no rating (script errors) |
| `shop-9` | that failure only, for the whole run: a checkout that locks the stock of a variant while it pays, and refuses the buyers who wait (checkout contention) |
| `shop-10` | that failure only, for the whole run: every request kept in memory and never released, so response times drift up (memory leak) |

The segments name no failure on purpose, so that a tester finds the failure by measuring it; the
mapping is written here and in the description of the `OCTOPET_MODE` variable.

The samples request the paths `<OCTOPET_MODE>` picks on pet.octoperf.com: the Playwright one
reads `<OCTOPET_HOST>/<OCTOPET_MODE>/app/`, the K6 one `<OCTOPET_HOST>/<OCTOPET_MODE>/api`.
Monitors are not available to users: this playbook relies on the bench report alone, and says so
where a monitor would have helped.

## Before you start

- **The public instance is shared, and it is reset every night.** A tester cannot reset it.
- **Its load cap counts the requests in flight.** On a default instance, that is 100 per mode and
  200 across the instance; the public instance sets its own numbers, shown on its page of the modes.
  A test of 20 to 50 users with pauses between its pages stays under the cap. Other testers' load can
  use up the total, and then `fixed` refuses requests too: `503` at once, with `Retry-After: 1` and
  the text "Octopet is at its load cap". That is a refusal of capacity, not a failure of the shop.
  A run that reaches the cap measures the cap, not the mode: the report says so, and the run is
  done again when the instance is quieter.
- **A run spends credits**; the validation runs of step 3 do not.
- **The three samples of a project share their variables**: one `OCTOPET_HOST`, one
  `OCTOPET_MODE`, one `octopet_credentials`. Switching `OCTOPET_MODE` switches it for every
  sample of the project.
- **Keep one load generator.** The sample takes its accounts from one shared file, and the demo
  accounts are not split per load generator: two generators share accounts, and a checkout then
  fails with 409 `EMPTY_CART` even on `fixed`. One Virtual User on one location gives one load
  generator for a load of this size.
- **`shop-10`, the memory leak, needs about an hour at a constant load.** This demo does not run
  it; say so when the user asks for it.
- **Playwright needs a plan with real-browser users.** `sanity_check_scenario` and
  `get_scenario_matching_plans` say when the plan refuses it.

## Steps

### 1. Connect and choose a project

`get_current_user` opens the session. `list_workspaces` and then `list_projects_by_workspace` find
the project to use; `create_project` makes one when none fits (a name of 80 characters at most).

### 2. Create the sample Virtual User

`create_sample_virtual_user` takes the `projectId` and a `type`: `JMETER`, `K6` or `PLAYWRIGHT`.
When the project lacks them, it creates the variables `OCTOPET_HOST`, `OCTOPET_MODE` (`fixed`) and
`octopet_credentials`, and it keeps them when they exist. It attaches the SLA profile "OctoPet
demo" to a JMETER or K6 sample, and "Core Web Vitals" to a PLAYWRIGHT one. Each call makes a new
Virtual User and runs nothing. Report the sample's name and its `url`.

### 3. JMeter only: apply the correlations, then validate

The JMeter sample ships uncorrelated: its correlation rules are saved with the project, not applied.

- `list_correlation_rules` shows them.
- Once the user confirms, `apply_correlations_to_virtual_user` rewrites the Virtual User. It is
  asynchronous: poll `get_task_result` at the cadence of `octoperf://skills/async-polling`.
- Then `sanity_check_virtual_user` (static checks, no credits) and `validate_virtual_user` (a
  functional check of one user, no credits). Poll `get_virtual_user_validation` until it is
  `finished`. A failing validation goes to `octoperf://skills/validation-triage`.

K6 and PLAYWRIGHT samples have no correlation step: go to step 4.

### 4. Build the scenario with one load generator

`create_scenario_ramp_up` with:

- `virtualUserIds`: the id of the one sample.
- `providerId` and `locations`: one location of a provider the workspace can run on.
  `list_public_docker_providers` lists the public ones, `list_docker_providers_by_workspace` the
  workspace's own.
- `users`: 20 to 50, 30 to start with.
- `rampUpSec`: 60. `holdForSec`: 180. A short run.

A JMeter profile pauses for its think time between steps, shown by `get_scenario` under
`engine.settings.thinkTime`. For a buyer, 3 to 6 seconds is realistic. If the profile differs, set it
with `patch_scenario`, after reading `octoperf://schema/scenario`, the schema every patch payload is
built from.

### 5. Switch OCTOPET_MODE to shop-3

No tool updates a variable in place, so the variable is replaced:

1. `list_variables` gives the id and the description of `OCTOPET_MODE`.
2. `delete_variable` takes that id. It is destructive, and it removes `OCTOPET_MODE` for every
   sample of the project: confirm with the user first.
3. `create_constant_variable` with the `projectId`, the name `OCTOPET_MODE`, the value `shop-3`
   and the description `list_variables` gave, so that the table of modes stays with the variable.

To run one failure only, give its segment as the value (`shop-7` for the slow pool) instead of
`shop-3`.

### 6. Check, get the go, run

`sanity_check_scenario` is a pre-flight with no credit cost: it lists every issue, from ERROR to
INFO, with the user profile to fix. An ERROR makes `run_scenario` refuse the scenario, so fix each
one first.

Before the run, state what it costs: its duration (about four minutes), its load (the users), and
the plan that hosts it, from `get_scenario_matching_plans`, with `list_active_subscriptions` for the
tests left on the account. Then wait for the user's explicit go for this run: an earlier go or a
plan approved before does not carry over.

`run_scenario` starts the test and returns the bench result ids.

### 7. Follow the run

The run lasts about four and a half minutes, so poll about every 30 seconds, the cadence of
`octoperf://skills/async-polling`.

- `get_bench_result` gives the `state`, the terminal check: `FINISHED`, `ABORTED` or `ERROR`.
- `get_bench_status` gives the progress, a percentage, for the progress line. It is not the terminal
  check.
- `get_bench_live_summary` gives the hits per second and the error percentage while it runs.
- On `ERROR` the load never started: read `list_bench_docker_logs`, and report the cause.

Stopping a run is the user's call (`stop_bench_result`); never stop one on your own.

### 8. Read the report

The report's metrics are written once the run is terminal.

- `list_bench_reports_by_project` finds the report of this run; `get_bench_report` lists its items,
  each with an id and a `@type`. `get_bench_report_markdown` reads the whole report at once, for a
  first look.
- `get_report_threshold_alarms` on the `ThresholdAlarmReportItem` gives the SLA breaches: severity,
  threshold and observed value. The thresholds of the "OctoPet demo" profile fire on one interval, so
  one bad second is a breach. When the report has no such item, the SLA verdict is the scenario's
  Pass Criteria (`octoperf://skills/sla`).
- `get_report_errors` on the `ErrorsReportItem` gives one sample per failed request: `timestamp` in
  epoch milliseconds, `errorMessage`, `elapsedTime`, and `tags` written as `key=value`, among them
  `actionPath`.
- `list_bench_load_generators` confirms that one load generator ran.

### 9. Group the errors

Group the samples in two passes:

1. by second: `timestamp / 1000`, the integer part;
2. within a second, by what failed: the `errorMessage`, the `actionPath=` tag, and the status code.

The status code is not a field of the sample. For each group, fetch one exchange with
`fetch_bench_error_http`, giving the `benchResultId`, the value of the sample's `actionPath` tag and
its `timestamp`: it returns the request, the response's status, its headers (where `Retry-After`
shows) and its body. Fetch one per group, never one per sample.

Under `shop-3`, the failures take turns: each failing second runs one failure, the next such second
belongs to the next failure, and over a test about one request in ten of each kind meets each
failure. The errors therefore cluster on those seconds. The playbook does not depend on their order:
each group is named from its own signature in step 10.

Some failures are latency, not errors. A slow search or a slow payment that still succeeds shows in
the response times of its action, not in the errors: read the slowest actions with
`get_report_top_values` and the statistic table with `get_report_table_values`. A memory leak
shows as response times creeping up over about an hour at a constant load: `get_report_line_chart_values`
over time.

### 10. Name each failure by its signature

[octoperf://skills/octopet-demo/references/failure-signatures](references/failure-signatures.md)
read it when the report shows failures to name: its table maps each signature to its failure,
and lists the two signatures that are not failures.

### 11. Explain each cause and its fix

[octoperf://skills/octopet-demo/references/failure-signatures](references/failure-signatures.md)
read it to explain each named failure: its cause in the shop, and the fix that clears it,
and why the load cap and the per-address limit have no fix.

### 12. Back to the healthy path

Replace `OCTOPET_MODE` the way step 5 does, with `fixed` as the value. Confirm the deletion with
the user first.

To show the SLA green, run the scenario again from step 6 on `fixed`, and compare the two reports of
the same scenario: the report on `fixed` shows no threshold alarm. A `503` on `fixed` with
`Retry-After: 1` and the text "Octopet is at its load cap" means the instance's cap was reached by
other load: report it as a capacity refusal, not a failure, and say so.

## What to report

The sample's name and `url`, the run's id and `url`, the SLA verdict, each failure named by its
signature with its cause and its fix, any load-cap refusal named as capacity, and the
`OCTOPET_MODE` the project is left on.

## See also

- `octoperf://skills/async-polling` — the cadence and the terminal conditions of steps 3, 6 and 7.
- `octoperf://skills/validation-triage` — a validation that fails in step 3.
- `octoperf://skills/scenario-diagnosis` — the general reading of a failing run.
- `octoperf://skills/bench-reports` — the report items and the reader of each.
- `octoperf://skills/sla` — the thresholds of the "OctoPet demo" profile and how they fire.
- `octoperf://skills/scenario-composition` — the load shapes, the think time and the Pass Criteria.
