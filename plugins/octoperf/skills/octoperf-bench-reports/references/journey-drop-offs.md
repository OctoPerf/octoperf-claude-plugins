---
name: octoperf-bench-reports/references/journey-drop-offs
description: Read when you need where a run's iterations stopped in a Virtual User's steps, the drop-offs of its journey, and which rows of a tree or a table to read for them.
---

# A run's journey and its drop-offs

To draw how a run's iterations went through a Virtual User's steps, and where they stopped,
read a `StatisticTreeReportItem` without storing it (`get_report_tree_values` with `item`, see
`octoperf://skills/report-item-editing`, *Reading an item without storing it*) with the metrics
`HITS_TOTAL` and `ERRORS_TOTAL`. Its rows come in journey order — the report's Virtual Users by
name, then setUp, main and tearDown, then each Virtual User's action tree, a container before
its children — so `get_virtual_user` and its whole action tree are not needed.
`get_report_table_values` orders its rows the same way, all Virtual Users merged.

- **The steps** are the container rows: a row another row names as its `parentPath`, a
  `⫽resources` row aside (it names its request). A step's depth is the length of its
  `parentPath` chain.
- **Executions** of a step are its `HITS_TOTAL`, **failed executions** its `ERRORS_TOTAL`: on a
  container row they count the container itself (see *`Hits` vs `Hits (CONTAINER)`* in the
  `semantic-gotchas` reference).
- **Iterations**: when the steps sit under one top container, the executions of that row;
  otherwise the executions of the first step every iteration runs.
- **The drop-off** between two consecutive steps is the executions of the first minus those of
  the next.
- **The iterations an error stopped at a step** are counted by no stored data: infer them from
  what the engine does on an error.
  - JMeter, Playwright and Selenium Virtual Users follow the error policy of their user
    profile, `errorHandling` in its engine settings; setUp and tearDown rows follow
    `onSampleError` of the engine settings' `setUp` and `tearDown` instead. Read it on the
    scenario the run used: `get_bench_result` gives its `scenarioId`, `get_scenario` its user
    profiles, each naming its Virtual User by `virtualUserId`.
    - `START_NEXT_THREAD_LOOP` — a failed execution ends its iteration: a step's failed
      executions are the iterations stopped there;
    - `CONTINUE` — the iteration goes on to the next step: a drop-off comes from elsewhere (a
      condition, the end of the run);
    - `STOP_THREAD`, `STOP_TEST` and `STOP_TEST_NOW` — the first error ends the Virtual User or
      the whole test: every following step drops;
    - a failed Playwright step ends its spec, which then fails as one sample under that policy.
  - K6 Virtual Users have no error policy: a failed request or `check()` does not stop the
    iteration, only a thrown exception does.
- **What skews it**: a step inside a loop counts one execution per turn, more than the
  iterations; the iterations still running when the run stops show as a drop on the last
  steps.
