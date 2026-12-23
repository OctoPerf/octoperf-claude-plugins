---
name: octoperf-live-load-investigation
description: Use when a performance question is best answered by changing the load of a test while it runs — find the breaking point in one test, step by step, back off when the system under test suffers, or stay longer on a level to see a leak or a drift. Triggers on "how many users can it take", "find the breaking point", "where does it saturate", "push until it breaks", "lower the load, it is suffering", "keep this level longer". Covers the live load margin to declare before the run, the step plan the user confirms, how long to hold a step, the signs of saturation in the live summary, and the limits of the live tools. Requires the OctoPerf MCP server.
---

# Live load investigation — find the limit in one running test

The live tools change the load of a RUNNING STANDARD test without stopping it. They turn a series
of runs (100 users, stop, 200 users, stop…) into one test you steer: raise the load step by step
while watching the system under test, back off when it suffers, stay longer where something
drifts. This page is the method; `octoperf://skills/scenario-composition`, *Changing the load of a
running test*, is what each tool does.

Reach for it whenever the question is a level the user does not know yet: "how many users can it
take", "where does it break", "is it stable at that level". A fixed-profile test answers it only by
guessing the right profile up front.

## Before the run: the margin decides what you can do

**A test can only go above its profile, or past its end, within the live load margin declared
before `run_scenario`.** Without a margin, a target is capped at the profile's peak and the test
cannot be extended: you can only lower the load, down to the floor. Find this out before the run,
never once it is running.

- **Plan the peak you mean to test**, near the expected breaking point: the steps stay within the
  live load range of the installation, when it sets one (25 % on OctoPerf's SaaS; `minVus` of
  `get_live_load_state` gives the floor), up with the margin and down to the floor. Never work
  around the range, for instance by planning a larger peak to lower it afterwards: the range is
  for adjusting it. Shape it as a ramp-up to a level known to be comfortable, then a long hold.
- **`extraVusPercent`** raises each profile's peak by at most the live load range of the
  installation, when it sets one (25 % on OctoPerf's SaaS): the highest level to try is the peak
  times (1 + `extraVusPercent` / 100). Size it for the highest level the user wants to reach, with
  room above the expected limit.
- **`extraDurationSec`** lets the test run past its planned end: steps × step duration, plus the
  time to back off and confirm, beyond what the profile already holds. Where the installation sets
  a live load range, it is at most that percent of the planned duration (25 % on OctoPerf's SaaS),
  and a larger one is refused at launch (`LIVE_LOAD_MARGIN_OUT_OF_RANGE`); with no range, it is not
  bounded.
- Set both with `create_scenario_*` (`extraVusPercent`, `extraDurationSec`), or `patch_scenario` at
  `/liveLoad` (`extraDurationMs` there). **The load generators are sized on the margin from the
  start; the subscription must allow the extended duration per test**: say so when you propose it.
- Once the margin is set, before `run_scenario`, run `sanity_check_scenario` and quote, per user
  profile, the extra users, load generators and memory its `LIVE_LOAD_MARGIN_COST` info reserves,
  used or not. The scenario-level `LIVE_LOAD_MARGIN_COST` info gives how long the test may
  then be extended.
- A user profile run by iterations never changes live: run the investigated profile by duration.

## Agree the plan with the user

Every live command is **Destructive**: it changes a real load on the system under test. Before
the first one, propose a plan and get it confirmed, naming the account (`get_current_user`):

- the levels to try (for example +25 % per step, or 100 → 150 → 200 → 300 users), and the ceiling
  never to pass, at most the margin's maximum;
- how long each step holds;
- the criteria that end the climb: the user's (a p95 limit, an error rate, an SLA profile,
  `octoperf://skills/sla`) or the signs of saturation below;
- what happens then: back off to the last good level, hold it, extend it.

Once confirmed, send the commands the plan names without asking again; anything outside it (a
higher ceiling, a longer extension) is asked first. **Stopping the test stays the user's
decision**, through `stop_bench_result`: lowering the load is your way to protect the system under
test, down to the floor, never a stop. Below the floor, only a stop goes lower, and it is the
user's.

## One step

1. **Send it with a transition.** `scale_live_load` (`percent`, `transitionSec`) moves every user
   profile run by duration together and keeps the mix realistic: 125 raises each one by a quarter
   of the users it is heading to, so successive steps compound. `set_live_load_target` (`users`,
   `transitionSec`) moves one profile, when one journey is investigated. A transition of 30 to 60 s
   avoids a spike that would measure the burst rather than the level.
2. **Wait for the level to be reached.** `get_live_load_state` gives `targetVus`, reached at
   `transitionEndMs` (on that profile's own clock), and `measuredVus`, the users the load
   generators last reported, a few seconds behind. For JMeter, wait until `measuredVus` meets
   `targetVus`; for k6, `measuredVus` shows the target itself, so wait for
   `transitionEndMs` instead.
3. **Hold the level long enough to read it**: at least `windowMinutes` of `get_bench_live_summary`
   once reached, plus a minute for the response times to settle. Use a short window (1 or 2) so it
   covers this step only, and pass `since` to read the figures of the interval
   (`octoperf://skills/bench-reports`, *Watching a running test*; pacing in
   `octoperf://skills/async-polling`).
4. **Note the step**: users, hits/s, average and p95 response time, error %. The comparison between
   steps is the result; a single step says little.

## Reading the steps: the signs of saturation

- **Throughput stops following the users.** Below the limit, hits/s grows in proportion to the
  users. At the limit it flattens while users keep growing: the system serves no more, the extra
  users wait in its queues.
- **Response times climb.** p95 rising while hits/s stays flat is the same queue seen from the
  user's side. A p95 rising step after step, at a constant level, is a drift, not a limit (see
  *Stay longer*).
- **Errors appear**: timeouts, 5xx, connections refused. Judge them on the error %, never on the
  length of the error list.
- **Check the load generators before blaming the system under test.** The summary's load
  generator counters, and the trust caveats of `octoperf://skills/scenario-diagnosis`: an
  overloaded load generator flattens hits/s and inflates response times on its own. That is a
  limit of the test, not of the system: say so, and propose more load generators for the next run.

The **capacity** is the last step where hits/s still grew and the criteria held; the **breaking
point**, the first one where they did not. Report both, with the table of steps.

## Back off, then confirm

- **Back off** to the last good level, or below, down to the floor, with `set_live_load_target` or
  a `scale_live_load` under 100, as soon as a criterion breaks: the system under test is protected
  and the test goes on.
- **Watch the recovery.** Response times and errors back to the levels of that step mean the limit
  is a capacity. They staying high at a lower load mean something did not recover — a queue that
  does not drain, a leak, a pool exhausted: that is a finding of its own.
- **`hold_live_load`** freezes a profile where it is, a ramp included: the way to stop a climb at
  once on a level that just turned bad, before deciding. Below the floor it is refused.

## Stay longer: leaks and drifts

`extend_live_load` (`durationSec`) adds time to every user profile run by duration, within the
margin's `extraDurationSec` (at most 25 % of the planned duration on OctoPerf's SaaS, where the
installation sets a range). Hold the level of interest and watch, poll after poll, whether the
response times or errors move at a constant load: a slow climb is a leak or a drift, and the
monitors (`octoperf://skills/monitoring`) say which resource grows. `get_live_load_state` gives
each profile's `endMs` and the latest it can reach, `maxEndMs`, both counted from that profile's
own first request of the main phase.

## Limits

- **The live load range bounds everything**: a target above a profile's `maxVus` is applied
  capped, a target below its `minVus` is raised to it, a hold below it is refused, an extension
  past `maxEndMs` is shortened; the answer says what was applied. Read `get_live_load_state` before
  a step to know what is left.
- **Only a RUNNING STANDARD test changes**, and only its user profiles run by duration that have
  not ended. A target or a hold on a profile run by iterations, or already ended, is refused; a
  scale or an extension skips it.
- **For k6, a removed user finishes its current iteration**: a descent takes up to one iteration
  longer than its transition.
- **Commands are rate-limited.** A step every minute is far below the limit; a burst of commands is
  refused with a 429.
- **The history is kept**: `list_live_load_commands` lists every change, who sent it (`username`)
  and when, its kind, and what was asked when the live load margin capped it or the floor raised
  it. Once the run is ended, the report (`get_bench_report_markdown`) shows the steps in its curves: use both to write the
  conclusion.
