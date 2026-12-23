---
name: octoperf-bench-reports/references/running-test
description: Read when a run is still going and you need its figures before its report is final, namely the live summary, its polls, how to judge its errors, and when the report can be read.
---

# Watching a running test

A report of a run still going is partial, so watch the run as it goes with `get_bench_live_summary`,
called with the `benchResultId` of the run, as `run_scenario` returned it:

- `windowMinutes` (1 to 60, default 5) sets the look-back of the recent figures: hits/s, error %,
  average and p95 response time, the slowest actions and the top error groups.
- Call it again while the run is running, passing as `since` the epoch-ms time of the previous
  call: the summary then adds a *Since previous poll* column with the figures of that interval.
  Pace the calls as `octoperf://skills/async-polling` says.
- Judge the errors on `ERRORS_PERCENT`, never on the error list. The list is built from the same
  capped error samples as `ErrorsReportItem` (see *Quirks by report item type* in the
  `semantic-gotchas` reference): once the samples of
  a request and response code are captured, the later errors leave none. The list can therefore be
  short, or empty, while the error rate is high; it names examples, not a count. The real count of
  one of its actions is `count_bench_errors`, from the tags of one of its samples.
- The summary tells whether the test should go on; it does not decide. Stopping is the user's
  decision, through `stop_bench_result`: never stop a run on the strength of one summary.
- Once the run is ended, read its full report with `get_bench_report_markdown`. The live figures
  cover a window of a run still going, not its final numbers.
- It refuses like the report reads (see the skill's *Before reading: the run's data must be
  up to date* section): a 409 names the run whose data is
  outdated. Ask the user before updating that data, then retry.
