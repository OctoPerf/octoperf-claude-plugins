---
name: octoperf-apm-trace-investigation
description: 'Use when a request of a load test is slow and the question is why, by correlating the report with the traces of an APM. Triggers on "why is this request slow", "find the traces of the slow requests", "correlate the report with Jaeger / Datadog / Dynatrace / my APM", "what do I give the developers". Covers the W3C Trace Context integration to switch on before the run, the octoperf baggage that links a trace to its request, the fast and slow traces to compare, the span that dominates, the evidence sheet for the developer and the check of the fix. Requires the OctoPerf MCP server and access to the traces of the APM, through its own MCP server or its API.'
---

# APM trace investigation — why one request is slow under load

The report says that a request is slow, and how slow it gets as the load rises. It cannot say what
the application does during that time. An APM can, but only for the requests it traced. This page
joins the two: the report finds the request and its curve, the traces explain one slow occurrence
of it. You read and report; you never claim or apply the fix.

## Before the run: no W3C, no traces to correlate

Traces exist only for the runs that send them. Before `run_scenario`:

- `list_apm_integrations`: the project needs a `W3C_TRACE_CONTEXT` integration.
- Otherwise, with the user's word, `create_apm_integration` adds one. It applies to every scenario
  of the project.
- The APM must copy the `baggage` of the requests onto its spans, or its traces carry no `octoperf.*`
  key to join on. `octoperf://skills/monitoring` says which engines send the headers.
- A run without the integration has no traces to correlate. Say so to the user. Never guess the
  cause from the traces of another run or another project.

## How to think about it

Two systems each hold half of the answer. The question is always the same: which requests of the
test, at which load, are slow, and what does a slow one do that a fast one does not?

| | The report | The APM |
|---|---|---|
| Knows | Each request's response time as the load generator measured it, its average and p90, the Virtual Users over time | The spans of each sampled request, their durations and queries, and the `octoperf.*` baggage |
| Sees | Every request of the run, at every moment | A sample of the requests, each one decomposed |
| Cannot see | What the application does inside a request | The load: how many users ran at that moment, and the requests that were not sampled |

The bridge is the `octoperf.*` baggage: `octoperf.test` is the bench result id, and `octoperf.vu`,
`octoperf.transaction` and `octoperf.request` place the request in the run. Add the time window of
the test and the duration of the request. Nothing else links a trace to a request of the report.

## 1. Observe: what is slow, and how it behaves under load

- Read the report with `get_bench_report_markdown`, then the request's row in the table values
  with `get_report_table_values`: its average and p90, against the requests beside it.
- Then its shape under load. `get_report_line_chart_values` (`buckets` about 60) charts the response
  time beside the Virtual User count over time. Its inline `item`, a `LineChartReportItem` whose
  metric filters `actionPath`, changes no report; `get_report_table_values` takes one too. The item's
  shape is in `octoperf://skills/report-item-editing`.
- The `actionPath` value is read with `get_report_tag_values`, never typed from the report's labels:
  its separator is `⫽`, and the filter needs its parent tags first, `userProfileIndex`, then
  `virtualUserName`.
- Read two facts from the curve. The cost at low load: a request already slow with a few users is
  slow in its code path, whatever the load. Whether it drifts while the load stays constant:
  something degrades as the test goes. The line chart gives the average per bucket, not the p90: the
  p90 of a phase is not available, and the sheet gives the whole run's p90.

## 2. Target: find the traces of that request, in that window

- `octoperf.test` is the bench result id. The window of the run is the `start` and `end` (epoch ms) of
  its row in `list_bench_results_by_project`: `get_bench_result` has no start.
- In the APM, filter the traces on `octoperf.test` and `octoperf.request` when the request carries
  it, with the request's value, over the window. Playwright: on `octoperf.transaction`. K6: on
  `octoperf.request` when the script tags the request with a `name`, on `octoperf.transaction`
  inside a `group`; with neither key, on `octoperf.vu` and the window, then keep the traces whose
  root span's URL is the request's. Check each key's value on one trace before filtering on it.
- Keep the slow ones with the minimum duration of step 3.
- The traces are a sample, not every request: the rate is the `tracesPerSecond` of the integration,
  shown by `list_apm_integrations`. A slow request that was not traced is no evidence against the
  others.

## 3. Compare: one fast trace and one slow trace of the same request

Always compare two traces of the same request. The fast one is among the first traces of the
low-load window early in the test, with no minimum duration. The slow one is a typical one from the
plateau or late in the test, with a minimum duration near the plateau's level on the curve of step 1
(its buckets' average there): never the slowest of the run, which is an outlier. One slow trace shows what the request does; only the pair shows what
changed. Compare the span count, the structure (which span nests under which), each span's duration,
and the time no span covers. Say so when the span count is the same in both: that is itself a finding,
the same structure.

| Reading | What it suggests |
|---|---|
| Same structure, slower spans | Contention on a shared resource |
| One query repeated per item | N+1: a query per row of a list |
| More spans in the slow trace | The work grows with the data |
| Time no span covers | Waiting outside the instrumented code (a pool, the CPU, a lock, the garbage collector): an open question, never a cause |
| A high cost already in the fast trace | The code path itself |

## 4. Read the query

Open the span that dominates the slow trace: its statement, or its endpoint for a span that is no
query, and its `octoperf.*` attributes. An APM shows more than queries, so read what the span holds.

What is visible may point to a cause: a function applied to a filtered column defeats its index, a
query without a filter reads the whole table, a query per item is the N+1 above. Write it as a
hypothesis only. The trace shows the statement, not the plan the database chose.

## 5. Hand the evidence to the developer

The developer gets an evidence sheet, filled from what you read:

```
Test: <bench result id>, scenario <name>, load profile <users, ramp, plateau>
Request: <name as the report shows it>
Numbers: low load, average <ms>; plateau, average <ms>; whole run, p90 <ms>
Traces: fast <trace id or link, time into the test>; slow <trace id or link, time into the test>
Finding: <what the comparison shows, in the words of the reading>
Hypothesis: <the suspected cause, marked as one>
Open questions: <what the traces do not settle>
```

Report the evidence. Never present the cause as proven, and never apply the fix: the developer
decides.

## 6. Verify the fix

Once the developer has deployed the fix and a run after it exists, read its curve and one of its
traces the same way, as steps 1 to 4. Starting that run with `run_scenario` needs the user's word, and
so does `create_comparison_report` on the two runs, which writes a report. The proof is the curve that
stays flat under load, and the new structure of the trace, more than the average: a lower average with
a curve still rising under load is not fixed.

## Limits

- The traces are sampled. A count of traces is not a count of requests, and a rare slow request may
  never be traced.
- The APM's root span is "incomplete": its parent is OctoPerf's span, which the APM does not hold.
  That is expected.
- The APM's durations exclude the network, OctoPerf's include it. Compare shapes and orders of
  magnitude, not milliseconds, and set the report's averages against the APM's medians, saying so
  in the sheet.

## A worked example

```
search: about 200 ms at 2 VUs, rising from 0.4 s to 1.1 s during a 20-VU plateau.
Traces: 24 spans in every trace; about 20 queries on order_line per request, 13.5 ms each early,
34.7 ms late; gaps up to about 275 ms in the slow ones.
Reading: same structure, slower queries late (contention); 20 queries per request (N+1); gaps
outside the code (an open question).
Hypothesis: upper(item_id) defeats the index on order_line.
After the fix: 4 spans, about 9 ms, flat under load.
```
