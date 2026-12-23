---
name: octoperf-bench-reports
description: Use when reading or interpreting an OctoPerf bench report — picking the right `get_report_*_values` tool for a given report item, understanding the difference between flat, trend and comparison reports, reusing a report's shape through a report template, decoding semantic gotchas (Hits vs Hits CONTAINER, 304 cache hits skewing throughput, Playwright per-step row types, etc.). Triggers on "what's the right tool for this report item", "explain this metric", "how do I read this trend report", "compare these two runs", "save this report as a template", "apply my template to this report", "at what load does the response time take off", "what does parallelRunsSupported mean", "why is the Network row 24ms while page.goto is 364ms", "DELTA computeType". Complements `octoperf-scenario-diagnosis` — that skill walks the diagnosis workflow, this one is the report item-by-report item reading guide. Requires the OctoPerf MCP server.
---

# OctoPerf — Reading bench reports

A `BenchReport` is a polymorphic document. Its `items` array carries
20+ report item types (charts, tables, top-N, insights, …), each backed by
its own `get_report_*_values` tool. This skill maps every report item you
can encounter to the right tool, calls out the **semantic gotchas**
that have repeatedly tripped LLMs, and explains the trend-report
architecture.

> **Editing** a report item's metrics/filters (not just reading them)? See
> `octoperf://skills/report-item-editing` — it covers the allow-select
> workflow (`get_report_item_allow_select` → `get_report_tag_keys` /
> `get_report_tag_values` → `validate_report_item` → `patch_bench_report`).

## The BenchReport shape — one quick anchor

[octoperf://skills/bench-reports/references/report-shape](references/report-shape.md): read it
when you need how a report is organised (its runs, its configs, its items) before reading one.

## Finding a project's runs, and the run behind a report

To list a project's runs, or to find the run a report belongs to, call
`list_bench_results_by_project(projectId)`: each row is a run, and its `reportIds` name the
reports citing it.

- **The planned peak** is the peak of virtual users the scenario plans, from its user profiles.
- **The measured peak** is what ran: the highest number of active virtual users over the run,
  summed across its load generators, so far while it runs.
- A run whose report was deleted is still listed.

## Before reading: the run's data must be up to date

A bench result holds its samples in the shape the current analysis
queries expect only once its data has been updated. A run recorded
before the last data model change still holds the previous shape, and
the metric queries never look there: every report item answers **empty** —
not "old numbers", not an error. Zeros read as a finding, which is how
an outdated run becomes a fabricated diagnosis.

So the report tools refuse rather than answer empty:

| tool | on data that is not up to date |
|---|---|
| the 12 `get_report_*_values`, plus `get_report_insights` / `_errors` / `_threshold_alarms` / `_textual_monitors` | **refuse**, naming the runs concerned — per report item, so only the runs that report item actually reads |
| `get_report_tag_keys` / `get_report_tag_values` | **refuse** — an empty tag set reads as "this run has no action, no region" |
| `get_bench_report_markdown` | **refuse**, naming the runs concerned — a document of empty sections reads as a finished diagnosis |
| `export_bench_report_pdf` | **refuse** — a PDF of empty report items is a document the user forwards |
| `list_bench_reports_by_project` | answers, carrying `reportIdsNeedingDataUpdate` / `reportIdsBeingUpdated` |
| `create_trend_report_by_name` / `_by_tags` / `_by_creation_date` | answer, carrying the project's runs the trend will not be able to plot |
| `create_comparison_report` | answers, carrying the compared runs whose column would read empty |
| `get_report_item_allow_select`, `validate_report_item`, `patch_bench_report`, `get_bench_report` | answer as usual — editing a report item reads its schema, not samples |
| the seven report-template tools | answer as usual — a template is a layout, it holds no samples |

When a read refuses:

1. `get_report_data_status(reportId)` — sorts the report's runs into
   `upToDate` / `needsUpdate` / `updating` / `unknown` (`unknown` = the
   run could not be read at all, usually deleted).
2. **Ask the user first.** Updating rewrites the run's stored data,
   takes minutes on a large run, and is not reversible.
3. `update_report_data(reportId)` — launches one update per run that
   needs it and returns a `taskId` for each.
4. Poll each task with `get_task_result` (see
   `octoperf-async-polling`), then re-read the report item.

A task that ends FAILED on a `N problem(s) met while migrating…`
message updated what it could and left the rest behind: the run then
counts as up to date while the report items that depended on the missing
part still read empty. Pass that message to the user verbatim — it
names what was left out — and do not re-run the update expecting a
different outcome.

Two rules when talking to the user:

- A refusal is not "the test recorded nothing" — say the report's data
  needs updating first, and name the runs.
- Never call it a *migration*. The report's data is being **updated**.

## Report item → tool mapping

For every report item type that's reachable from MCP. Each tool takes the item either by
`itemId`, stored in the report, or as `item`, its JSON, stored nowhere — the way to read what no
stored item carries without writing the report (`octoperf://skills/report-item-editing`,
*Reading an item without storing it*):

| `@type`                              | Tool                                                  | Returns                                                                    |
|--------------------------------------|-------------------------------------------------------|----------------------------------------------------------------------------|
| `SummaryReportItem`                  | `get_report_summary_values`                           | `columns`, one per item metric (`key`, `id`, `type`, `unit`, `filters`), and `values` keyed by column `key` |
| `BarChartReportItem`                 | `get_report_summary_values` *(same shape as Summary)* | `columns` and `values` keyed by column `key`                               |
| `StatisticTableReportItem`           | `get_report_table_values`                             | `columns`, and `rows` in journey order: `actionPath` → `values` (and `deltas` on a DELTA table) keyed by column `key`; `top` keeps the highest first-column rows, highest first |
| `StatisticTreeReportItem`            | `get_report_tree_values`                              | `columns`, and `rows` in journey order: `virtualUserName` + `phase` + `actionPath`, its `parentPath`, → `values` keyed by column `key` — per-VU split; `top` keeps the highest-ranked rows, highest first |
| `TopReportItem`                      | `get_report_top_values`                               | `TopResult`: `top` (action path → score) and `curves` (action path → its curve); `buckets` caps each curve, `top` the actions |
| `PieChartReportItem`                 | `get_report_pie_values`                               | `PieValues`: one series per metric naming its `metric`, label → count; `top` keeps the largest slices |
| `LineChartReportItem`                | `get_report_line_chart_values`                        | `LineChartValues` (one series per metric, naming its `metric` column; `x`=epoch-ms, or the X metric when the item has an `xAxis`); `buckets` caps the points per series |
| `PercentilesChartReportItem`         | `get_report_line_chart_values`                        | Same shape — percentile curve, always against time; `buckets` does not apply |
| `StackedChartReportItem`             | `get_report_stacked_chart_values`                     | `StackedChartValues`: one `metric`, beside `points` (`x` + per-series map); `buckets` caps the points, `top` keeps the largest series and the others go to `other` |
| `AreaRangeChartReportItem`           | `get_report_area_range_values`                        | `AreaRangeResult` (`curve` vs `reference`, `rmse`); `buckets` averages consecutive points, ignored on a SUMMARY reference |
| `InsightsReportItem`                 | `get_report_insights`                                 | `ReportInsights` (severity + value + its `unit` + drill-in report item)    |
| `ErrorsReportItem`                   | `get_report_errors`                                   | `List<BenchError>` (capped samples, no count)                              |
| `ThresholdAlarmReportItem`           | `get_report_threshold_alarms`                         | `List<ThresholdAlarm>` (per-breach)                                        |
| `TextualMonitorReportItem`           | `get_report_textual_monitors`                         | `List<TextualCounterValue>` (string-valued monitor samples)                |
| `LoadGeneratorsChartReportItem`      | `get_report_load_generators_values`                   | `LoadGeneratorsValues`: the `injectors` it reads and its `series`, max over the LGs (`perInjector` splits them); `buckets` caps the points per series |
| `LoadGeneratorsTreeReportItem`       | `list_bench_load_generators`                          | Same source as the chart — tree is just a different rendering              |
| `TextReportItem`                     | *(no tool — descriptive markdown)*                    | n/a — `item.description` carries the markdown                              |
| `SynopsisReportItem`                 | *(no tool — scenario metadata)*                       | n/a — render the synopsis section in the UI for the user                   |
| `TrendConfigReportItem`              | *(no tool — read `configs`)*                          | n/a — the selectors live in the report's `TrendReportConfig`               |
| `MonitorsTableReportItem`            | `get_report_monitors_table_values`                    | One row per monitor connection of the run: `connectionId` (for `get_monitor`), `description`, `agentId` (the agent that polled it), `connectionName`, `monitorType`, `counterPaths`, `alarmCount`, worst `severity`; `top` keeps the first rows in the backend's order |

Three follow-up tools to keep in mind:

- After `get_report_errors`, count an action's real errors with `count_bench_errors`, from the tags of one of its error samples: the count is never capped, the samples are.
- Then drill into a specific failed sample with `fetch_bench_error_http(benchResultId, actionId, timestamp)` — returns the full request + response of that one breach. `get_report_errors` and `fetch_bench_error_http` hand back text: a Playwright failure is stored with the colors its runner produced — in `errorMessage` and, since the body *is* the error there, in the response body too — and they drop them. The web UI renders them instead, so a screenshot shows colors the tool never returns.
- For non-text bench-result artefacts (Playwright `trace.zip`, screenshots, HAR), `download_bench_result_file(benchResultId, filename)` returns a presigned GET URL (single-use, ~5 min) — fetch the bytes directly with your code interpreter. `read_bench_result_file_lines` only handles text.

## A run's journey and its drop-offs

[octoperf://skills/bench-reports/references/journey-drop-offs](references/journey-drop-offs.md):
read it when you need where a run's iterations stopped in a Virtual User's steps.

## Semantic gotchas

[octoperf://skills/bench-reports/references/semantic-gotchas](references/semantic-gotchas.md): read
it when a figure reads oddly, before you explain it to a user.

## Trend reports

[octoperf://skills/bench-reports/references/trend-and-comparison](references/trend-and-comparison.md):
read it for a trend report: which runs its selectors match, and what changes in its items.

## Comparison reports

[octoperf://skills/bench-reports/references/trend-and-comparison](references/trend-and-comparison.md):
read it for a comparison report: its fixed list of two to four runs, and how its items show them.

## Report templates

[octoperf://skills/bench-reports/references/report-templates](references/report-templates.md): read
it when you save a report as a template, apply one, or review the workspace templates.

## Report configuration caveats

- `Time range` filtering applies to **simple reports only** (not
  comparison reports), and only after the run is `FINISHED`. Applying
  a time range to a running test is a no-op.
- The per-report caps `maxPercentiles` / `maxColumns` / `maxPies` /
  `maxStatistics` / `maxLines` are enforced when **adding** metrics;
  report items that pre-date the cap keep their over-the-limit metric lists.

## Watching a running test

[octoperf://skills/bench-reports/references/running-test](references/running-test.md): read it
when the run is still going and you need its figures before the report is final.

## Pitfalls

- **Don't read zeros as a result.** A report item that refuses because its run's data is not up to date is not a run without traffic. See [Before reading](#before-reading-the-runs-data-must-be-up-to-date) — and never present the two as the same thing.
- **Don't call a `get_report_*_values` tool with the wrong item type.** Each tool checks the `@type` and rejects unrelated report items with `IllegalArgumentException`. The error message points at the right tool.
- **Don't read a half-finished bench's report.** If `get_bench_result(benchResultId).state` is not yet `FINISHED`, the values are partial. Label the read as preliminary and offer to come back once it is. `get_bench_status` returns a 0-100 progress percentage, so it can tell you *how far* the run has got but never *that it is done*.
- **Don't ignore `Trust caveats` from `octoperf-scenario-diagnosis`.** Load-generator overload underestimates response times; cache hits skew global numbers. Both surface in the bench report but the numbers don't carry the warning themselves.
- **A monitors table row counts alarms, it does not describe them.** `get_report_monitors_table_values` says how many alarms a connection raised and the worst severity among them; which threshold fired, when and for how long comes from `get_report_threshold_alarms` on the report's `ThresholdAlarmReportItem`.
- **Don't hand a user a `$RESULT(0)$`.** `get_bench_report_markdown` resolves the markers of Text items, but `get_bench_report` returns the raw `description`: read the texts from the Markdown, or substitute the markers from `benchResultIds`.
- **A template applied is a layout overwritten.** `apply_report_template` replaces the target report's items for good; there is no undo and no previous version to read back. Say so before calling it.
- **A `ThresholdAlarm` with 0-duration is an instantaneous breach.** Non-zero duration means a sustained one. Treat isolated 0-duration alarms as noise; clusters (multiple within seconds) are signal.
- **Playwright container rows can show negative response times.** The spec, its groups, `Before Hooks()` / `After Hooks()` and some `Expect` steps of a Playwright run can read negative (known defect). Don't propagate a negative value as an anomaly upstream; judge response times on the request rows (`subSampleType = Hit`). The same containers skew the curve-based Insights: a high `RESPONSE_TIME_GLOBAL_AVG` or `*_VS_RESPONSE_TIME` on such a run says little until checked against the request rows.
- **A Playwright run's received bytes are overstated** (known defect, about tenfold): `THROUGHPUT_TOTAL` / `Received Data` sum more than the requests carried, while the media-type donut is of the right order. Say so before drawing a bandwidth conclusion.

## See also

- `octoperf-scenario-diagnosis` — workflow for diagnosing a poor run (this skill is the reading guide; scenario-diagnosis is the action plan).
- `octoperf-validation-triage` — when the report shows the VU itself is failing.
- OctoPerf bench reports docs: <https://api.octoperf.com/doc/analysis/>
