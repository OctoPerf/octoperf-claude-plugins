---
name: octoperf-bench-reports/references/trend-and-comparison
description: Read when you need a trend report, which re-evaluates its selectors against the project runs at read time, or a comparison report, which holds a fixed list of two to four runs, and what each changes in its items.
---

# Trend and comparison reports

## Trend reports

A trend report compares the **anchor** benchResult (the one in
`benchResultIds[0]`) against a **dynamically-resolved** list of other
benchResults from the project. The matching is defined by the
`TrendReportConfig` inside the report's `configs`:

```
{
  "@type": "TrendReportConfig",
  "selectors": [{
    "@type": "TrendReportNameSelector" | "TrendReportTagsSelector" | "TrendReportCreationDateSelector",
    ...
  }],
  "shownResults": 20
}
```

Three selector types correspond to the three creation tools:

- `create_trend_report_by_name` — `TrendReportNameSelector` matching the report name of each run (its SIMPLE report, the UI's "Report name"): a report takes its scenario's name by default, and is matched by the name it has now (EQUALS / CONTAINS / STARTS_WITH / ENDS_WITH, with `_IGNORECASE` variants).
- `create_trend_report_by_tags` — `TrendReportTagsSelector` matching the tag intersection on bench results.
- `create_trend_report_by_creation_date` — `TrendReportCreationDateSelector` matching a `[fromMs, toMs]` window.

**The list is recomputed on every report read.** A run created after
the trend's `created` timestamp **will** appear on the next read if
it matches the selector — you don't need to recreate the report.

**Caps and the Reference Test.** A trend report holds at most **25
matched results** plus one **Reference Test** that cannot be
unselected. The Reference Test is preserved past the project's
default 100-result retention cap, and deleting it is blocked while a
trend report still uses it. Manual labels (Trend Manual Selection)
override the auto-generated bench names and live on the trend config,
not on the bench results themselves.

### What changes in a trend report's items

Three report item types behave differently in a trend context:

- `TrendConfigReportItem` — read-only display of the selectors. Use the report's `configs` directly.
- `StatisticTableReportItem` with **`computeType: "DELTA"`** — the table shows each value minus
  the value of the column just before it in `columns` (the first column has none), so read a
  delta against that previous column's `id` and `benchResultId`. Its sign reads by the metric: a
  positive delta of a response time or an error count is a regression, of a throughput an
  improvement. Use `get_report_table_values` as usual; the diff math happens server-side.
- `BarChartReportItem` titled *"Latest vs Reference Summary"* — one bar per matched run for each metric. Same `get_report_summary_values` call, just more values returned.

The other report items (LineChart, AreaRange, Pie, …) work the same; they
just plot the anchor by default.

## Comparison reports

A comparison report holds **2 to 4 bench results** labelled `Run A` /
`B` / `C` / `D` by default in report item legends. Unlike trend
reports, the result list is static — it's the snapshot in
`benchResultIds`, not a selector re-evaluated on read. To follow one
scenario over time, that's a trend report; to put a handful of named
runs side by side, it's this.

**Creating one:** `create_comparison_report(benchResultIds, names?)`.
The backend lays out the whole report from its own template — the
shared report items (user loads, statistics summary, comparison
table, response-code donut, response-time chart) each carry **one
metric per run**, followed by a detail section per run. Nothing has
to be duplicated by hand afterwards.

- **`benchResultIds` is the column order.** Index 0 is the first
  column. The Compare page sorts oldest-first before creating, which
  is the convention to follow unless the user says otherwise.
- **`names` labels the columns positionally** — one per run, or leave
  it out for the automatic `Run A` … `Run D`. The labels live in the
  report's `ComparisonReportConfig`, never on the bench results
  themselves, so renaming a column changes this report only.
- Every run must be **over** (FINISHED or ABORTED; a run in ERROR
  produced nothing) and **in the same project** — the report is filed
  under the project of the first run.
- Adding a fifth run later is not a thing: create another report.

**Reading one:** the `TextReportItem` descriptions of a comparison
report carry `$RESULTS$` and `$RESULT(0)$` markers. They are
placeholders the **web UI** substitutes at render time — through MCP
they come back raw. Resolve them yourself from `benchResultIds` (or
just describe the section) rather than showing a user a `$RESULT(0)$`.
The same goes for `$COMPANY_NAME$`, `$REPORT_NAME$`, `$REPORT_DATE$`,
`$PROJECT_NAME$` and `$SLA_PROFILES(resultId)$`. A PDF export renders
through the UI, so it shows the resolved text.
