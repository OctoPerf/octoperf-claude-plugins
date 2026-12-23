---
name: octoperf-scenario-diagnosis
description: Use when an OctoPerf load-test scenario has completed (or is running) and the user wants to understand why it failed, underperformed, or behaved unexpectedly. Triggers on "the load test failed", "why are response times so high", "high error rate in the scenario", "diagnose this bench", "the run looks bad". Walks the LLM through reading global metrics, narrowing scope, comparing against validation, and surfacing the right next step (re-validate, tune scenario, fix infra). Requires the OctoPerf MCP server and a `benchResultId` to investigate.
---

# OctoPerf — Scenario / bench-result diagnosis

A scenario run produced metrics that look bad — high error rate, high
response times, low throughput, premature stop. This skill walks the
diagnosis: read metrics → narrow down → match the symptom to one of
four root-cause classes → surface the right fix.

## Inputs

You need a `benchResultId` from one of:

- A user-supplied id (often from a Slack / email link they paste).
- The return of `mcp__octoperf__run_scenario(scenarioId)`.
- `mcp__octoperf__list_bench_reports_by_project(projectId)` filtered on `benchResultIds` for the UI deep-link.

If `mcp__octoperf__get_bench_result(benchResultId)` shows
`state ∉ {FINISHED, ABORTED, ERROR}` the test is still running.
Either wait and re-check, or surface what *has* been measured so far
with the caveat that it may change. When you do wait, follow
`octoperf-async-polling` — bounded `Bash sleep` between polls, cadence
sized to the scenario's expected duration. Use `get_bench_result.state`
as the terminal check; `get_bench_status` returns elapsed-% and is for
progress display only.

## Steps

### 0. Did the run even start?

[octoperf://skills/scenario-diagnosis/references/run-did-not-start](references/run-did-not-start.md)
read it when the bench result is in state ERROR or the scenario was refused at launch,
before you read any metric: the run may never have started.

### 1. Read global metrics first

```
mcp__octoperf__list_bench_reports_by_project(projectId)
# pick the report tied to your benchResultId, then
mcp__octoperf__get_bench_report(reportId)
# locate the SummaryReportItem in the returned items list, then
mcp__octoperf__get_report_summary_values(reportId, summaryItemId)
```

The default report's SummaryReportItem aggregates the test-wide values:
average response time, percentiles (p50/p90/p95/p99), hits per second,
total error rate, error count by type, total transactions, throughput.
Each value is keyed by its column, and `columns` names each one's
`id` and its `unit`: times in
MILLISECONDS, percents on a 0-100 scale, rates per second. The median
and the percentiles are computed over per-interval averages, not over
each request: they understate the slowest requests, a p99 most of all —
look at the maximum and at the errors before calling a p99 healthy.
**Don't dive into per-action data yet** — the global view tells you
which class of problem you're in.

**Trust caveat — load-generator overload.** Before reading any response
time, check whether the bench report has a `ThresholdAlarmReportItem`
firing on the load generators (CPU / memory / load average). If it
fires, the response times in the report are **underestimated**: the
load generator itself was the bottleneck, and JMeter's internal timing
becomes unreliable. `get_report_load_generators_values` on the
report's `LoadGeneratorsChartReportItem` shows the same counters over
time, and `perInjector: true` names the LG that saturated. Surface this as a confidence caveat ("response
times are suspect — LG was overloaded") before drawing conclusions,
and suggest re-running on the cloud or on a larger LG.

**Trust caveat — cache hits skew the global numbers.** JMeter's
`CacheManager` is enabled by default. When a recorded VU hits the
same URL repeatedly (typical on a session that revisits pages), the
server returns HTTP 304 Not Modified and JMeter records the sample —
but the response time / throughput then reflect a *cache check*, not
real load on the SUT. If `get_report_pie_values` on the response-codes
report item shows more than ~40% 304s, flag it: the visible numbers are an
optimistic floor, the real SUT cost lives in the 200 samples. To
diagnose the SUT, filter to status=200 when drilling into per-action
metrics.

**Trust caveat — fail-fast peaks.** When the response-codes pie shows
a peak of errors **correlated with the hit-rate peak**, the server is
failing fast (errors return short, cheap responses). The apparent
throughput spike is illusory — read the error rate **before** the hit
rate when a chart shows a sudden bump.

**LG monitoring caveats.**

- Recommended ceiling per LG: ~1000 hits/sec on a 4-8 CPU LG.
  Persistent CPU alerts above that volume usually mean the test
  exceeds a single LG's headroom — add LGs, don't blame the SUT.
- High CPU **after G1 Old collections start** is heap pressure, not
  CPU starvation. Check `G1 Old / collectionCount` on the LG-JVMs
  report item before recommending more LGs.
- On cloud LGs, `%UsedMemory` alerts essentially never fire (OctoPerf
  pre-provisions). When they fire on an on-prem agent, **another
  process on the host** is the cause — the JVM alone won't trigger it.
- An empty `LoadGeneratorsChartReportItem` (hosts) on an on-prem run
  usually means **IP Spoofing is enabled** on that LG, which disables
  agent monitoring entirely — not "no data".

### 1b. Run the insights heuristics

[octoperf://skills/scenario-diagnosis/references/insights-heuristics](references/insights-heuristics.md)
read it when the report has insights to classify, to map each one that fired to its
root-cause class.

### 2. Classify the run

Match the metrics against one of these patterns:

| Pattern                                                              | Likely class                                | Where to look next                                                                                                                                                     |
|----------------------------------------------------------------------|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| High error rate (>5%), low load                                      | **Functional regression**                   | Validation skill — the VU itself is broken; don't analyze perf                                                                                                         |
| High error rate (>5%), high load                                     | **System under stress**                     | Server-side capacity / config — surface to user, OctoPerf-side fix is rare                                                                                             |
| Low errors, p95 climbing with load                                   | **Bottleneck (application)**                | Per-action / per-server metrics to identify the slow request                                                                                                           |
| Low errors, p95 flat-high, `CONNECT_TIME_VS_RESPONSE_TIME` fires     | **Bottleneck (infra: TLS / keep-alive)**    | Check the HTTP server config — enable keep-alive, increase resourcesPool. Symptom: connect time = 40%+ of RT                                                           |
| Low errors, p95 flat-high, `LATENCY_VS_RESPONSE_TIME` fires          | **Bottleneck (server-side processing)**     | SUT-side: thread pool, DB pool, GC. Surface to user — outside OctoPerf control                                                                                         |
| Hits/s plateaus before VU plateau (`HIT_RATE_INFLEXION_POINT` WARN+) | **Soft cap (knee point)**                   | The SUT saturates mid-ramp — capacity is below the configured load. Re-run at the inflexion x-axis VU count to confirm the knee                                        |
| Low errors, flat p95, low throughput                                 | **Scenario misconfigured**                  | User-load profile (`list_scenarios_by_project` → scenario detail in UI)                                                                                                |
| Errors concentrated on one action                                    | **Specific endpoint broken**                | Re-validate the VU; that action probably already fails functionally                                                                                                    |
| Errors only at start of run                                          | **Warmup / cache cold**                     | Surface to user; rerun with warmup or longer test                                                                                                                      |
| Errors only at end of run                                            | **Resource exhaustion**                     | Memory / connection / DB-pool — server side                                                                                                                            |
| Recurring per-minute error pulses                                    | **Synchronicity artefact** *(not a VU bug)* | Fixed think-times → bursts of same-second requests, or an infra cron (firewall / WAF heartbeat). Randomise thinktime to disambiguate before assuming auth/state issues |
| Test stopped early                                                   | **Killed or planned stop**                  | `jmeter.log` signature distinguishes which — see `octoperf://skills/scenario-diagnosis/references/jmeter-log-signatures`                                               |

**Smoke-vs-load heuristic.** If a low-VU smoke run (1 user, 10-20
iterations) exists for the same scenario / VU, compare the per-action
error rates:

- **Same error rate on smoke and load** → the failure is independent of
  concurrency. It's a **VU bug** (bad assertion, stale recording, wrong
  variable). Hand off to validation-triage.
- **Higher error rate under load (or new errors appearing)** → the
  application breaks *because* of concurrency. **Server-side issue** —
  check monitoring, surface to the user. Don't edit the VU.

If no smoke baseline exists, propose creating one via
`create_scenario_ramp_up` (users=1, rampUpSec=0) before running at full
scale — that's an order of magnitude cheaper than diagnosing failures
post-hoc.

### 3. Confirm class against the VU's validation

If you classified the run as functional regression or "specific
endpoint broken", **don't try to fix it from metrics**. Validation has
the HTTP-level detail you need.

```
mcp__octoperf__list_virtual_users(projectId)
# Identify the VU(s) used by the scenario from the scenario detail
mcp__octoperf__get_virtual_user_validation(projectId, virtualUserId)
```

If the latest validation is also failing, the VU is broken regardless
of load — hand off to the validation-triage skill. If validation is
clean, the breakage emerged under concurrent load (race condition,
test data exhausted, rate limit hit) — that's a finding to surface to
the user, not a VU-edit task.

### 4. Surface the verdict

End with a clear summary the user can act on:

- **Verdict:** one sentence — "the scenario failed because X".
- **Evidence:** 2-3 metric/HTTP snippets from `get_report_summary_values` / `get_report_*_values` that back the verdict.
- **Next step:** one of:
  - "Re-validate the VU with `validate_virtual_user` — validation is failing too."
  - "Tune the scenario (user load profile, ramp-up) — current settings under-/over-load the target."
  - "Check the target environment — errors are server-side, not VU-side."
  - "Re-run the scenario with longer/shorter duration / different profile — the current run was too short / unsuited to the symptom."

### 5. Open the report for the user

For anything beyond high-level diagnosis (per-percentile graphs,
per-monitor metrics, custom dashboards) the OctoPerf UI report is far
better than another tool call:

```
mcp__octoperf__list_bench_reports_by_project(projectId)
```

Filter the result on `benchResultIds` to find the reports tied to this
run and render their `url` as Markdown links so the user can open them.

## Hybrid scenarios — split per-VU

[octoperf://skills/scenario-diagnosis/references/hybrid-scenarios](references/hybrid-scenarios.md)
read it when the scenario mixes several UserProfiles, such as JMeter virtual users with a
Playwright probe, before you compare or sum their per-VU rows.

## jmeter.log signature catalogue

[octoperf://skills/scenario-diagnosis/references/jmeter-log-signatures](references/jmeter-log-signatures.md)
read it when the test stopped before its planned duration, or a per-sample network error
needs its cause: the jmeter.log line or the Java exception says which.

## Anti-patterns

- **Don't re-run the scenario to "see if it's flaky"** unless the user explicitly asks. `run_scenario` is destructive (consumes credits) and rarely the right next move during diagnosis.
- **Don't drill into per-action metrics until the global view says you should.** Global metrics narrow the problem class in one call; per-action drilling without that context is expensive (tokens, tool calls).
- **Don't conclude from a half-finished test.** If `get_bench_result.state ∉ {FINISHED, ABORTED, ERROR}`, label the read as preliminary and offer to come back. Use the polling cadence in `octoperf-async-polling` to decide when to re-check.
- **Don't mix "the load test failed" with "the VU is broken".** The right tool is validation (which consumes no credits), not another load run (which burns credits). Surface the distinction to the user.

## See also

- `octoperf-validation-triage` — when the VU itself is failing.
- `octoperf-auto-correlation` — when failures are session/auth-state related.
- `octoperf-async-polling` — sleep cadence + terminal conditions when waiting on a running bench.
- `octoperf-live-load-investigation` — when the question is the level the system takes: find it in one running test rather than run after run.
- OctoPerf bench reports docs: <https://api.octoperf.com/doc/analysis/>
