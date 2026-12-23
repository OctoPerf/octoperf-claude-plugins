---
name: octoperf-scenario-diagnosis/references/insights-heuristics
description: Read when a run's report carries insights to classify, to map each InsightId that fired, at its severity, to a root-cause class and the next place to look.
---

# 1b. Run the insights heuristics

OctoPerf ships a `InsightsReportItem` in the default report — call
`get_report_insights` and let the platform classify the run for you.
One call returns up to ~15 insights tagged by severity (`ERROR` /
`WARN` / `INFO` / `PASSED`) with the heuristic's numeric value. This
is the fastest path to a classification — often skips the manual
table lookup in step 2, *Classify the run*, of the scenario-diagnosis skill.

```
mcp__octoperf__get_report_insights(reportId, insightsItemId)
```

Mapping of common `InsightId`s to root-cause classes (look at the
ones tagged `ERROR` or `WARN` first):

| `InsightId`                                                              | Severity at fire | What it means                                                                                  | Where to look next                                                                   |
|--------------------------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `RESPONSE_TIME_GLOBAL_AVG`                                               | INFO/WARN/ERROR  | RT drifts from the test's own average. Severity scales with deviation                          | `get_report_area_range_values` on the linked `inspect` report item                        |
| `RESPONSE_TIME_STD_DEVIATION`                                            | INFO/WARN/ERROR  | Wide spread between p50 and p99 — user experience is inconsistent                              | `get_report_line_chart_values` on a PercentilesChartReportItem                       |
| `STEP_BY_STEP_RESPONSE_TIME`                                             | INFO/WARN/ERROR  | One or two actions much slower than the rest — bottleneck on a specific endpoint               | `get_report_top_values` on Top Response Times                                        |
| `CONNECT_TIME_VS_RESPONSE_TIME`                                          | INFO/WARN/ERROR  | Connect time is a large fraction of RT → TLS handshake / no keep-alive / connection pool small | Check HTTP server config: enable keep-alive, increase `resourcesPool`                |
| `LATENCY_VS_RESPONSE_TIME`                                               | INFO/WARN/ERROR  | Latency (server time to first byte) is the bulk of RT → server-side processing bottleneck      | Surface to user — check SUT thread pool, DB, GC                                      |
| `HIT_RATE_INFLEXION_POINT`                                               | WARN/ERROR       | Hits/s plateaus before the VU count plateaus — SUT reached a soft cap mid-ramp                 | Confirm with VU-vs-hits chart; the inflexion x-axis is the saturation point          |
| `STEP_BY_STEP_ERRORS`                                                    | INFO/WARN/ERROR  | Errors concentrated on a few actions                                                           | `get_report_top_values` on Top Error Percentages; then drill via `get_report_errors`, and `count_bench_errors` for the real count |
| `PEAK_OF_ERRORS`                                                         | INFO/WARN/ERROR  | Errors spike at one moment (e.g. ramp inflexion)                                               | `get_report_line_chart_values` (USERLOAD + ERRORS_RATE) — what changed at that time? |
| `OVERALL_ERROR_4XX/5XX/NONE`                                             | INFO/WARN/ERROR  | Global error rate per family                                                                   | `get_report_pie_values` on the response-codes pie                                    |
| `THROUGHPUT_IMAGE_NEW_FORMAT`                                            | INFO             | Old image formats (JPEG/GIF) dominate                                                          | Optimisation hint, not a perf bottleneck                                             |
| `THROUGHPUT_IMAGE_OPTIMIZE` / `THROUGHPUT_CSS` / `THROUGHPUT_JAVASCRIPT` | INFO             | Bandwidth eaten by un-minified or un-compressed static assets                                  | Optimisation hint                                                                    |
| `THRESHOLD_ALARM`                                                        | (varies)         | A user-configured `ThresholdAlarmReportItem` fired (e.g. SLA breached)                         | The report item's metric tells you which monitor crossed which threshold                  |

Each `Insight` carries a `more` report item (the visual context) and
sometimes an `inspect` report item (the drill-down comparison —
typically an `AreaRangeChartReportItem`). Use the matching
`get_report_*_values` on those to surface evidence for the user.
Note that the **same numeric value** that flagged the insight is
also the `rmse` field of the `AreaRangeChartReportItem` linked from
`inspect` — they're literally the same heuristic, exposed twice.
