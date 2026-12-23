---
name: octoperf-bench-reports/references/semantic-gotchas
description: Read when a report figure reads oddly or is about to be explained to a user, to check the semantic gotchas that trip readers, such as Hits against Hits (CONTAINER), 304 cache hits, Playwright row types, per-item quirks, line charts and insights.
---

# Semantic gotchas

A field-collected list of values that *look* like one thing but mean
another. Each cost an LLM debug cycle in the past — surface them to
the user when reading the data:

## `Hits` vs `Hits (CONTAINER)`

- `Hits` (and its rates `Hits/s`, `Hits successful total`) count **HTTP samplers only**.
- `Hits (CONTAINER)` counts **everything else** — containers, logic actions (Loop / If / While), JMeter plugins, the VU root container.

When `get_report_top_values` returns a top-by-avg-RT where the highest
row is the **VU's root container** (no parent in the action tree),
the value is the *whole iteration's wall-clock* — including thinktime.
Ignore the container row when looking for slow *real* actions.

## Metric subtypes — not every sub-count is on every report item

An item accepts exactly the metrics `get_report_item_allow_select` returns in
`metricIdsBySampleType` for it — pass the item's JSON as `item` before building it;
`validate_report_item` returns `valid` false and a `violations` list, writing nothing;
`patch_bench_report` runs the same check as a pre-flight and refuses. The picks that trip up an LLM:

- `Errors % Error` is on a **0..100 scale**, so Insight thresholds expressed as integers in 0..100 compare to it directly.
- The median and the discrete percentiles (`RESPONSE_TIME_MEDIAN`,
  `RESPONSE_TIME_PERCENTILE_80 / 90 / 95 / 99` and their variants) are values over the whole window:
  they are offered on Summary, Table and Tree, and no chart plots them over time. The
  `PercentilesChartReportItem` plots the distribution of a base metric (Response Time, Latency, …)
  and does **not** accept them either.
- `Apdex` is defined on `Response Time / Connect Time / Latency` only — never on Top or Percentiles. It requires `satisfying` + `tolerating` thresholds, falling back to the global `ApdexReportConfig` on the report when unset on the metric.
- `Network Time = Response Time − Latency` — pre-computed server-side; the value is real even if no `Latency` curve appears in the report. No `StdDev` or `Apdex` variant exists.
- `Received Data` only supports `Total` and `Rate`; `Sent Data` adds `Average / Min / Max / StdDev / Total / Rate`. Asking for `Received Data Average` returns nothing.
- `UserLoad` is a **monitor sample** (not a hit metric). It shows up as the load-curve overlay on Line / Bar / Area charts but isn't selectable through the same picker as hit metrics.
- `HTTP methods` / `HTTP response codes` / `Media types count` / `Media types throughput` only appear on `PieChartReportItem` and `StackedChartReportItem`.

## Cache hits (304s) skew global numbers

JMeter's `CacheManager` is on by default. On any VU that revisits
the same URL within a session, the server returns HTTP **304 Not
Modified** and JMeter records the sample. The response time +
throughput then reflect a *cache check*, not real load on the SUT.

→ If `get_report_pie_values` on the response-codes pie shows more
than ~40% 304s, **flag it** when summarising: the visible numbers
are an optimistic floor; the real SUT cost lives in the 200 samples.

## Playwright per-step row types (Statistic*Tree*)

The same VU can emit many row types in `get_report_tree_values`,
the sample label's `{label, type}` JSON turned into path segments under
the spec's path: a group row ends `⫽<title> > <group>`, a step row
`⫽<title> > Actions⫽<label>` or `⫽<title> > Network⫽<host>`, and
each row's `parentPath` names the nearest of them present:

| `type` (of the sample label) | What it measures                                           |
|------------------------------|------------------------------------------------------------|
| (the spec row, no suffix)    | Wall-clock per spec iteration — source of truth for UX     |
| `GROUP` (`label="Actions"`)  | Sum of all `ACTION` durations                              |
| `GROUP` (`label="Network"`)  | Cumulative time in HTTP requests per iteration             |
| `HOOK` (`Before/After Hooks`)| Playwright setup / teardown                                |
| `ACTION` (`page.X(...)`)     | Single Playwright command duration                         |
| `EXPECT` (`expect.X(...)`)   | Single assertion duration                                  |
| `NETWORK` (`<host>`)         | Aggregate of every HTTP request the browser made           |
| `NAVIGATION`                 | DOM ready / load timing                                    |

**Cardinal rule: don't sum types — they overlap because Playwright is
async.** If `Network` GROUP says 2.5 s and `Actions` GROUP says 1.5 s,
the per-iteration wall-clock is **not** 4 s. Read the spec
row for the true wall-clock.

## Quirks by report item type

- `StackedChartReportItem` accepts **exactly one** metric — the toggle is `mode: ABSOLUTE | PERCENT`. Multi-metric stacked configs are not representable.
- `AreaRangeChartReportItem`: `referenceType = DATE_HISTOGRAM` (time-varying reference) or `SUMMARY` (constant average); `rangeType = RAW` (both metrics share a unit) or `PERCENTAGE` (mixed-unit comparison). Wrong combinations return a meaningless curve, not an error.
- `InsightsReportItem` emits a "not enough data" notice when the run has **<50 VUs or <20 minutes** — insights on shorter/smaller runs can be ignored or hedged.
- Insight thresholds are **percentages in 0..100** (not 0..1) — they govern the severity bucket (Passed / Info / Warn / Error). The same heuristic value can map to a different severity depending on the per-config thresholds.
- `StatisticTableReportItem` / `StatisticTreeReportItem`: if the source VU has `downloadResources=true`, every HTTP request action produces **two rows** — the request itself plus a `<request path>⫽resources` row aggregating all embedded assets, whose `parentPath` in the tree is the request. That row's hit count = total embedded sub-requests, not iterations.
- `ErrorsReportItem` (`get_report_errors`) returns **no count**: its samples are capped at **2 per `(loadGenerator, request, responseCode)` triple** on SaaS (on-prem can override), so never count the errors from that list. The real count of an action is `count_bench_errors`; the run's total is `ERRORS_TOTAL`, and its share `ERRORS_PERCENT`.
- `ErrorsReportItem` covers 3 trigger types: 4XX/5XX, engine-level Java exception (response code `-1`, header `HTTP/1.1 -1 - UNKNOWN`), and failed `ResponseAssertion`. Only the `assertions[]` field on a `BenchError` distinguishes assertion failures from non-2XX.
- `TextualMonitorReportItem`: filter is **monitor-connection-only** (no metric / location filters). An empty result means the connection emitted no string-valued counters this run.
- `MonitorsTableReportItem` lists the run's own copy of the monitor connections — SLA profiles included, load generator hosts and JVMs excluded since the report charts those in `LoadGeneratorsChartReportItem` items, read with `get_report_load_generators_values`. Its `connectionName` / `counterPaths` are tag values, ready to use as `SingleTermFilter` terms on a `MONITORING` metric. An empty `counterPaths` means the connection was configured but sampled nothing.
- `LineChartReportItem` with an `xAxis`: see *Reading a line chart by metric* below.
- `LoadGeneratorsChartReportItem` (hosts: `monitorType=HOST`; engines: `monitorType=JVM`, JMeter JVMs then K6 runtimes) plots the **four most telling counters of each family as max across all LGs**, not per-LG: the preferred counters of the monitor type first (hosts: `% CPU Idle`, `% CPU Usage`, `% Used Memory`, `Load Avg per CPU (1min)`; K6: `% Memory Used`, `% CPU`, `Goroutines`, `% GC Time`), then the counters carrying the most thresholds. `get_report_load_generators_values` returns those series; `perInjector: true` gives one per LG and counter, to name the LG that saturated.

## Reading a line chart by metric

A `LineChartReportItem` carrying an `xAxis` (`{"id": "USERLOAD", "type": "LOAD", …}`) plots
its curves against that metric instead of time. `get_report_line_chart_values` then returns,
per curve, one point per **class** of X values, ordered by `x` (fewer under `buckets`, below):

| Field   | Meaning                                                                                     |
|---------|---------------------------------------------------------------------------------------------|
| `x`     | Mean of the X values in the class — not the class centre                                    |
| `y`     | Mean of the curve over the time buckets of the class; each bucket weighs the same           |
| `min` / `max` | Lowest / highest bucket value of the curve in the class                               |
| `std`   | Sample standard deviation of those bucket values; 0 when `count` is 1                       |
| `count` | Number of time buckets in the class                                                         |

- Under `buckets`, the classes are merged in the order of x, into at most `buckets` points: each
  merged class takes ⌈classes ÷ buckets⌉ consecutive classes, the last one fewer. Its fields read
  over all its time buckets, each weighing the same: `x` is the mean of their X values, `y` the
  mean of the curve, `min`/`max`/`std` the spread of the bucket values, and `count` their number,
  the sum of the merged classes' counts. The output has no bounds, merged or not: a class is named
  by its `x` alone.
- The spread describes **bucket values, not requests**: `max` is not `RESPONSE_TIME_MAX`.
- A class with `count` 1 or 2 is weak evidence — a ramp crossed it once. Hedge on it, or read
  the classes around it.
- A bucket counts only where both the curve and the X have a value, so a curve with sparse
  samples (errors, a rare action) has fewer classes than the X alone would give.
- `binning`: `AutoBinning` keeps one class per exact X value when there are few of them
  (≤ 100, and at least 3 buckets each on average), else ~50 equal-width classes — whole-number
  widths for whole-number X such as USERLOAD. `FixedBinning(size)` aligns classes on
  multiples of `size`.
- `spread` (`NONE`, `STD`, `MIN_MAX`) only changes how the UI draws the band; the tool returns
  `min`, `max`, `std` and `count` whatever it is.
- In a comparison report each curve reads its X on its own run, so the curves of two runs
  line up on the same X scale even when their ramps differ in time.
- Each curve is binned on its own X values: two curves need not share their classes, nor
  their `x`. Compare them by `x` value, never by point index.
- The X inherits the curve's filters its sample type knows: a `virtualUserName` filter
  narrows the active users too, an `actionPath` filter does not (`LOAD` samples have no
  action).

Typical reads: the **knee** of `RESPONSE_TIME_AVG` against `USERLOAD` (where `y` starts
climbing faster than `x`), and the **saturation plateau** of `HITS_RATE` against `USERLOAD`
(more users, no more throughput). The time-based chart of the same item answers *when*; this
one answers *at what load*.

## Reading a line chart with a time span

A `LineChartReportItem` whose `xAxis` is a `TimeXAxis` (`{"@type": "TimeXAxis",
"spanIntervals": 3, "spread": "STD"}`) is still plotted against time, with a spread band. Each
bucket gets a **span**: itself and the buckets within `spanIntervals` sampling intervals on each
side. Without `buckets`, `get_report_line_chart_values` returns one point per bucket, ordered
by `x`, with the same fields as above, read over the span:

| Field   | Meaning                                                                                     |
|---------|---------------------------------------------------------------------------------------------|
| `x`     | Mean instant of the span, in epoch-ms (from the first bucket on a comparison): the bucket's own instant away from the edges and gaps |
| `y`     | Moving average of the curve over the span — **not** the raw bucket value                    |
| `min` / `max` | Lowest / highest bucket value in the span                                             |
| `std`   | Sample standard deviation of those bucket values                                            |
| `count` | Buckets in the span: `2 × spanIntervals + 1` (wider under `buckets`), fewer at the edges of the range or over gaps   |

- The raw bucket values are what the same item returns **without** its `xAxis`.
- `spanIntervals` counts the sampling intervals of each curve's own run, so in a comparison two
  runs with different samplings get spans of the same size over different durations.
- As against a metric, the spread describes bucket values, not requests.
- Under `buckets`, with `k` the series' bucket count divided by `buckets`, rounded up, only every
  k-th bucket is kept, as the centre of its span. The span is widened as needed to cover the k
  buckets: its half-width is the larger of `spanIntervals` and k ÷ 2 (rounded down), in sampling
  intervals. The output then holds at most `buckets` points.

## `parallelRunsSupported` in `ScenarioMatchingPlan`

When `get_scenario_matching_plans` returns plans with
`parallelRunsSupported`, that integer is the number of **simultaneous
instances of the scenario** the plan can host (typically 1 — only
matters with `maxTestsPerRun > 1`). It is **not** "max users the plan
will allocate". Any non-empty result means the run is launchable as
configured.

## KO matrix can be overridden by a ResponseAssertion

`get_report_errors` will return KO samples that look like 200/200 in
the recorded matrix — that's a `ResponseAssertion` firing on the
body. Check `assertions` on the `BenchError` before assuming HTTP
mismatch. Useful pointer:
`octoperf://skills/validation-triage` for the
full KO/OK matrix + assertion override.

## Insight `value` ≡ AreaRange `rmse`

When an `InsightsReportItem` fires with severity ERROR/WARN, its
`value` is **the same number** as the `rmse` of the
`AreaRangeChartReportItem` report item linked from its `inspect`. They're
the same heuristic exposed twice. Don't fetch both unless you want
to render the curve+reference visually.
