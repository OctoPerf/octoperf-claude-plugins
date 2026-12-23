---
name: octoperf-scenario-composition/references/live-load-tools
description: Read before changing the load of a running OctoPerf test with set_live_load_target, extend_live_load, scale_live_load or hold_live_load, before setting the live load margin of a scenario, and to read list_live_load_commands or get_live_load_state.
---

# The live load tools

A test in state RUNNING, in STANDARD mode, can change while it runs. Both changes are sent to
the bench result, never written into the scenario:

- `set_live_load_target` sets the concurrent users of one user profile, by its profile id. The users
  ramp linearly to the target over `transitionSec` (at once when omitted). A target is brought into
  the profile's live load range: below its floor (`minVus`: the planned peak less the live load
  range of the installation, rounded down; 0 when it sets none) it is raised to the floor. So a
  target of 0 holds the floor when the installation sets a range (to go lower, stop the test), and
  brings the profile to 0 users when it sets none.
- `extend_live_load` adds `durationSec` to the end of each user profile run by duration. Each
  one ends `durationSec` later than its current end: the planned one, or the one a previous
  extension set.
- Both apply only while a profile runs: once its load end has passed, live extensions included,
  `set_live_load_target` refuses it and `extend_live_load` skips it.

Both are capped by the scenario's **live load margin**, its `liveLoad` field: `extraVusPercent`
raises each profile's peak by at most the live load range of the installation, when it sets one
(25 % on OctoPerf's SaaS; a margin of 20 lets a profile peaking at 100 users reach 120, rounded up),
and `extraDurationMs` lets it run that much past its planned end: where the installation sets a
range, at most that percent of the test's planned duration (25 % on OctoPerf's SaaS); with no
range, it is not bounded. A larger margin is refused at launch (`LIVE_LOAD_MARGIN_OUT_OF_RANGE`)
when the installation sets a range. Without one (`{0, 0}`),
a target is capped at the profile's peak and the test cannot be extended; lowering the load is
possible down to the floor. Set it before the run: `extraVusPercent` and `extraDurationSec` of the
`create_scenario_*` shortcuts, or `patch_scenario` at `/liveLoad` (the duration in ms there). A
profile limited in iterations keeps its peak and its end. The load generators are sized for the
margin, so it costs capacity from the start. Never work around the range, for instance by planning a
larger peak to lower it afterwards: plan the peak you mean to test; the range is for adjusting it.

`scale_live_load` (the action "scale all user profiles") changes every user profile run by duration
at once: each one's users go to `percent` / 100 of the users it is heading to (its last target,
else its users now), so 100 changes nothing and 50 halves the load. Each is capped at its own live
load margin and raised to its floor, ramping over `transitionSec` (at once when omitted). A profile
run by iterations, or
already ended, is skipped. Use it to move the whole test together; `set_live_load_target` moves
one profile.

`hold_live_load` keeps one user profile where it is: its target becomes the users it is expected
to run when the command is received, at once, so a ramp in progress stops there until a new
target. It is refused like `set_live_load_target`, and below the floor of the range with a
BelowRangeException, nothing changed: set a target within the range first, or stop the test.

Every profile run by duration changes live, whatever its engine. A profile run by iterations is
refused for a target and skipped by an extension; an extension is refused when no profile can
take it. For k6, a removed VU finishes its current iteration, so a descent takes up to one
iteration longer than its transition.

`list_live_load_commands` gives the history, oldest first, with who sent each command (`username`):
each target, its `kind` (TARGET, HOLD, or SCALE with its `percent`) and `askedVus` (above `vus` when
the margin capped it, below when the floor raised it), and each extension with its `endMs`, the profile's new end in ms since that
profile's first request of the main phase, and `askedDurationMs` (above `durationMs` when capped).
`get_live_load_state` gives, before a change, each profile's expected users, its measured users
(`measuredVus`: the users its load generators last reported, null when none did lately; capped at
the target for k6), its range (`minVus`, its floor, and `maxVus`, its cap), its current end, and
its last target: `targetVus` (its users,
capped; null without one or once it ended), reached at `transitionEndMs` (ms since that profile's
first request of the main phase, its clock may read up to 5 s ahead; null without one). Each
profile also has its own `elapsedMs`, counted from its own first request of the main phase (0
until then): the top-level `elapsedMs` counts from the earliest one, so the two clocks differ for
a profile that started later. For k6, `measuredVus` equals the target: k6 keeps its
margin allocated and reports the steered level.
