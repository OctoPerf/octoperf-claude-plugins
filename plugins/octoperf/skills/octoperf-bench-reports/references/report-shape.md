---
name: octoperf-bench-reports/references/report-shape
description: Read when you need how a bench report is organised before reading any of it, namely the runs it aggregates, its configs, its polymorphic items, and what the markdown document of the whole report shows.
---

# The BenchReport shape — one quick anchor

```
BenchReport {
  id, projectId, name, benchResultIds,         // — the runs the report aggregates
  configs:  [ApdexReportConfig | TrendReportConfig | ...],  // global settings
  items:    [polymorphic BenchReportItem...]   // — what's visible on the page
}
```

- A **regular report** has 1 entry in `benchResultIds` (the run it
  was generated for) and items that pull values from that run.
- A **trend report** has 1 entry too (the *reference* anchor) and a
  `TrendReportConfig` in `configs` whose `selectors` are
  re-evaluated **dynamically at read time** to pull in other matching
  runs. See the *Trend reports* section in the `trend-and-comparison` reference.

To read a report, always start with:

```
mcp__octoperf__get_bench_report_markdown(reportId)
```

One Markdown document of the whole report: a header table with one
column per run (Scenario, State, Started, Ended, Duration, Regions,
Load generators, Virtual users), then one section per report item in
report order, titled ``## <name> (<TYPE> · item `<id>`)``. `buckets`
(default 20) caps the points of each chart series, `top` (default 10)
the rows of each table or top, both within 1..200. A section not
rendered yet says so and names its item id.

How the document reads:

- **Names as the web UI shows them.** An item without a name is titled
  by its metric (a one-metric donut or area chart: `HTTP Response Codes`)
  or by its type label (`Line Chart`, `Results Tree`); a user profile
  without a name reads `<virtual user> in <location>`. The text markers
  of Text items (`$RESULT(0)$`, `$RESULTS$`, `$SLA_PROFILES(n)$`…) are
  already resolved.
- **Literal names.** Action, threshold and connection names are written
  as they are: only `<` reads `&lt;`, and `\`, `` ` ``, `*`, `[`, `]`,
  `|` (and `_` or `~` where they would format) carry a backslash.
- **Raw numbers with their unit as an enum** (`MILLISECONDS`, `BYTES`,
  `PERCENT`): convert for the user, never guess the unit.
- **Insights carry a Unit column**: `PERCENT` for every insight, `COUNT`
  for `THRESHOLD_ALARM` (a number of alarms). An insight comparing a
  curve to a reference (`RESPONSE_TIME_GLOBAL_AVG`,
  `CONNECT_TIME_VS_RESPONSE_TIME`, `LATENCY_VS_RESPONSE_TIME`,
  `HIT_RATE_INFLEXION_POINT`…) is an RMSE in percent of the curves'
  maximum, not milliseconds.
- **Load generator series** read `Host ⟩ % CPU Usage` or
  `JVM ⟩ Memory ⟩ % heap memory used`; the generators they cover are
  named once under the chart (`Load generators: …`).

To zoom on an item — more points, more rows, a section not rendered —
call `get_bench_report(reportId)` for the item's metrics and filters,
then dispatch on its `@type` per the table of the skill's *Report item → tool mapping*
section.

The value tools take two optional narrowings, and omitting both returns everything. `buckets`
caps the points of each series (at least 1, no upper bound): a long series is aggregated over
equal time ranges, an item with an `xAxis` has its classes merged or its spans strided, an
area-range chart averages consecutive points, and a percentiles chart ignores it. `top` caps the
rows, slices, series or actions to the first ones in the tool's order (see the skill's *Report
item → tool mapping* table). On a run longer than a few minutes, pass `buckets` (e.g. 60). An
empty field is left out rather than sent as null: a time point of a line chart holds only `x` and
`y`, a tree row without a parent has no `parentPath`, and a stacked point with nothing folded has
no `other`.
