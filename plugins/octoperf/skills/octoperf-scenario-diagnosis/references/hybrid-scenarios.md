---
name: octoperf-scenario-diagnosis/references/hybrid-scenarios
description: Read when a scenario mixes several UserProfiles, such as JMeter virtual users with a Playwright probe, to read its per-VU tree values without comparing or summing rows that overlap.
---

# Hybrid scenarios — split per-VU

When a scenario has multiple UserProfiles (e.g. N×JMeter for load +
1×Playwright probe — see `octoperf-real-browser-probe`), the default
report's `StatisticTableReportItem` aggregates across all of them.
Use the tree variant to split by VU:

```
mcp__octoperf__get_report_tree_values(reportId, statisticTreeItemId)
```

Each row carries its `virtualUserName` — group by it, then nest by
`parentPath`, before reading. Two important caveats when reading a hybrid run:

**1. Don't compare Playwright vs JMeter per-action timings naïvely.**
For the same target URL:
- JMeter measures *server-side HTTP response time* (TTFB + transmission).
- Playwright per-ACTION row measures the *Playwright command*
  (e.g. `page.goto` duration including JS exec + render, *or* just
  `page.click` time = the click + paint, the resulting navigation is
  separate). The numbers reflect different things.
- The browser also **caches** between actions within the same context
  — subsequent visits to the same URL look much faster than JMeter's
  cache-clearing iterations. This is real user behaviour, but it
  doesn't mean the SUT is fast.

The best apples-to-apples are the first homepage visit (Playwright's
`page.goto('/')` order 9 vs JMeter's `GET /` parent) — and even
then, the Playwright probe is 1 VU vs N JMeter VUs, so no contention.

**2. Playwright tree rows have multiple types — learn the
hierarchy.** The Playwright VU rows in the tree carry
the sample label's `{label, type}` JSON turned into path segments under
the spec's path: a group row ends `⫽<title> > <group>`, a step row
`⫽<title> > Actions⫽<label>` or `⫽<title> > Network⫽<host>`, and
each row's `parentPath` names the nearest of them present. Types you'll see:

| Type                                  | What it measures                                                                        |
|---------------------------------------|-----------------------------------------------------------------------------------------|
| (the spec row, no suffix)             | Wall-clock per spec iteration (the source of truth for user-perceived journey duration) |
| `GROUP` (label=`Actions`)             | Sum of all `ACTION` durations (overlaps with `Network` since Playwright is async)       |
| `GROUP` (label=`Network`)             | Cumulative time spent in HTTP requests per iteration                                    |
| `HOOK` (label=`Before/After Hooks()`) | Playwright setup / teardown overhead                                                    |
| `ACTION` (label=`page.X(...)`)        | Individual Playwright command duration                                                  |
| `EXPECT` (label=`expect.X(...)`)      | Individual assertion duration                                                           |
| `NETWORK` (label=`<host>`)            | Aggregate of every individual HTTP request the browser made (hits=total requests)       |
| `NAVIGATION`                          | Whole-page nav timing (DOM ready, load)                                                 |

**Don't sum types** to compute total time — they overlap (Playwright
is async). The spec row is the wall-clock. If a hybrid
scenario reports `Network` GROUP = 2.5s and `Actions` GROUP = 1.5s,
the real per-iteration time is *not* 4s — the spec row will show
~1.4s (the actual wall-clock).

**`Hits (CONTAINER)` vs `Hits` in TopReportItem.** When
`get_report_top_values` returns the container's action path at the top
(the JMeter VU's root container), the
value is the *whole iteration's elapsed time* — including thinktime
and all sub-actions. That's expected, not an anomaly. To find the
slowest *real* action, ignore the container and any `.resources`
aggregate.
