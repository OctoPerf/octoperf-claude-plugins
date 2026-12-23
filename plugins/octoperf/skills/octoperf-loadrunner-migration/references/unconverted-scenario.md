---
name: octoperf-loadrunner-migration/references/unconverted-scenario
description: Read when the unconverted list reports a MISSING_SCRIPT, SCRIPT_SEQUENCE, ITERATION_COUNT, RENDEZVOUS_POLICY, SCENARIO_TYPE, SCHEDULED_START, SCHEDULE_DURATION, LOAD_GENERATOR, ITERATION_PACING, SLA_RULE or WAN_EMULATION entry, to set the user profile, the load, the SLA or the network the Controller ran with.
---

# Unconverted scenario

## `MISSING_SCRIPT` — the scenario arrived without its scripts

A `.lrs` group points at its script by absolute Windows path —
`C:\\Users\\…\\aos-web-html\\aos-web-html.usr` — so an upload holding the
scenario alone carries none of them. `function` names the script and
`facts` is an `ImportFileFacts` holding the same name.

**This is why an import can come out empty.** A group whose script is not
in the archive has nothing to run and makes no user profile; a scenario
whose every group is in that state makes no scenario. Without this entry
the result is a project with no Virtual User, no scenario, and an
`unconverted` list that says nothing — which reads as a conversion that
found nothing to do.

Named once per script however many groups run it, since uploading it
settles all of them: four groups running one journey from four cities is
one file to find.

What to do: zip the Controller folder **and** the script folders together
and import again. The scripts are usually beside the `.lrs` on the
machine that ran the test — 33 of the corpus's 36 scenarios have theirs
in the same repository, even though the path written in the file points
somewhere else entirely.

## `SCRIPT_SEQUENCE` — three trees, one script

Not a defect and nothing to repair. A LoadRunner script runs three
sequences and an OctoPerf Virtual User is only the repeated one, so
`vuser_init` and `vuser_end` each became a Virtual User of their own,
named `<script> - vuser_init` and `<script> - vuser_end`.

It is reported because nothing else says so: without this entry the
three trees look like three unrelated Virtual Users.

**If you imported with a provider, this is already done.** The scenario
conversion attaches `vuser_init` as each profile's **Set Up** and
`vuser_end` as its **Tear Down**, so the two extra Virtual Users are
wired rather than loose. Read the entry to know they exist and check the
session below; there is nothing to move.

Without a provider there is no profile to attach them to. Put the init on
the user profile's **Set Up** and the end on its **Tear Down** yourself —
`octoperf-scenario-composition` covers how. Keeping the init inside the
repeated body instead would sign in again on every iteration, which is a
different test.

Then check the session. A Set Up runs in a thread group of its own, so
cookies and variables it acquires do not reach the iterations. If
`vuser_init` signed in and the actions depend on that session, either
move the sign-in into the repeated body or correlate the session
properly — `octoperf-auto-correlation`.

## `ITERATION_COUNT` — two counts, pick one

`default.cfg` and `default.usp` disagree about how many times the
actions run. `facts` is a `LoadRunnerIterationFacts` with both numbers:
`runLogic` from the `.usp`, `settings` from the `.cfg`.

VuGen keeps them in step; a hand-edited script does not have to.
Resolving it would be picking one at random, so both are handed over.
Ask which the test ran with, then set it on the user profile of the
scenario — not on the Virtual User, which has no iteration count of its
own.

Usually you can leave it alone. A Controller schedule that states a
duration keeps its Vusers iterating until the duration elapses whatever
the script's count says, so an imported profile is bounded by its
plateau and not by iterations. The count matters when the schedule runs
until the iterations finish instead — see `SCHEDULE_DURATION`.

An upload with no scenario has nowhere to put the number at all, which
is the other reason to read this entry.

## `RENDEZVOUS_POLICY` — the barrier is there, confirm the numbers

`lr_rendezvous` converted: a rendezvous action is in the tree under the
name the script gave it. What is **not** in the script is how many users
it waits for and for how long — those live in the Controller.

So a policy was chosen: every user, released after thirty seconds,
across the whole test. `facts` is an `ImportRendezVousFacts` stating
exactly that. Ask whoever configured the Controller and correct it if
those are not the numbers, with `patch_virtual_user`.

A rendezvous also needs enough concurrent users to be reachable. A
barrier waiting for 100% of users in a scenario ramping up one user at a
time releases only on the timeout, which is a test that measures the
timeout.

## `SCENARIO_TYPE` — the scenario states its size in a third way

Two ways are read. One enumerates its Vusers, so a group of ten is ten
entries under `{GroupChief}` and the count is how many there are. The
other states a percentage per group, and the total comes from the
schedule. 34 of the 36 corpus scenarios are the first, 2 are the second.

Anything else lands here, and a goal-oriented scenario is the case to
expect: it has no Vuser count at all, adjusting one at run time until it
reaches a target hit rate or response time. OctoPerf has no load shape
that chases a target, so there is nothing to convert and nothing was
guessed.

Ask what the scenario was aiming for, then express it as a load a
Vuser count can produce: read the last report the customer has, take the
throughput the target implies, and pick a plateau that reaches it. Say
plainly that this is a translation and not a copy — a goal-oriented run
and a fixed-Vuser run do not fail the same way.

## `SCHEDULED_START` — the run was held back

The Controller waits a delay, or a wall-clock date and time, before its
first Vuser starts. The imported scenario starts as soon as it is run.

Nothing to repair in the scenario. If the delay was there to line the run
up with something — a batch window, a nightly job, another team's test —
reproduce it with `schedule_scenario_once` or
`schedule_scenario_cron` instead, where a start time belongs.

## `SCHEDULE_DURATION` — it ran until the iterations finished

The schedule states no duration: it runs until every Vuser has played
the iterations its script asks for, and stops. How long that takes is a
property of the target, not of the scenario, so there is no number to
convert. The profile ramps up and holds for no time.

Two things to set, both on the user profile:

- the **iteration count**, from the script's `default.usp`
  (`RunLogicNumOfIterations`) — see `ITERATION_COUNT`;
- a **plateau long enough** that the iterations finish inside it. Take
  the iteration count times the slowest iteration the customer has
  measured, and add margin. Too short truncates the test; too long is
  harmless, because the profile stops when its iterations are done.

If nobody knows how long an iteration takes, run one Vuser for one
iteration with `validate_virtual_user`, read the duration, and multiply.

## `LOAD_GENERATOR` — the load came from somewhere named

A group runs on a machine the scenario names rather than on the
Controller's own. The name is in `function`.

This is the one thing an import cannot carry over. An OctoPerf scenario
chooses a provider and a region; a hostname says nothing about either,
and `lg-paris-01` may or may not be in Paris. Every group of the
reference corpus runs on `localhost`, and two of its scenarios declare
generators beside it — so what you are looking at is the customer's own
topology.

Ask where each named generator actually sits, then pick the matching
region per user profile with `update_scenario`. `list_public_docker_providers`
and `list_docker_providers_by_workspace` give what is available. If the
generators were all in one place, one region for the whole scenario is
the faithful answer.

## `ITERATION_PACING` — the pace is stated the other way round

`facts` is a `LoadRunnerPacingFacts` with the `type` VuGen wrote and its
bounds in seconds.

An OctoPerf pacing is a **minimum iteration duration**: "a new iteration
every 60 seconds", counted from the previous start. That is what
LoadRunner's `Const` pace means too, and it crosses over untouched.

`After` does not. "60 seconds **after** the previous iteration ends"
adds 60 to whatever the iteration took, so under load it produces fewer
iterations per hour than a 60-second interval does — and the gap widens
exactly when the target slows down, which is when the measurement
matters. Converting it as a pacing would run the test slower than the
customer asked for and say nothing about it, so it was left out.

Two ways to settle it, and the choice belongs to whoever owns the test:

- **Keep the think-time shape**: add a delay of that many seconds as the
  last action of the Virtual User's repeated body. Exact, and the pause
  shows up in the tree where a reader will find it.
- **Keep the rate**: set a pacing of the pause plus the iteration
  duration the customer measures. Simpler, and it holds the throughput
  steady rather than the pause.

A `type` that is neither `Asap`, `Const` nor `After` is a pace this
importer has no sample of. VuGen offers random variants and writes their
bounds — `RunLogicRandomPaceMin`, `RunLogicAfterPaceMax` — in every file
whatever the choice, so the bounds in `facts` may be defaults rather than
the numbers in force. Open `default.usp` and read the block before
setting anything.

## `SLA_RULE` — the thresholds are there, attach them

The scenario was given service-level rules. 4 of the corpus's 36 were;
the other 32 carry the SLA document and nothing in it, so an entry here
means somebody actually set one.

**An entry with `facts`** is the rules that converted. `facts` is a
`LoadRunnerSlaFacts` listing the **SLA profiles created**, each named
after the transaction its rules watch — `Full-Process`, `Trx01-URL`. They
exist in the project and are **attached to nothing**, on purpose: a
profile is checked wherever it sits in the tree, and which container that
is depends on how the script was converted. Attach each profile to the
container of the same name. If the container is called something else
because the transaction name did not survive — see `STEP_NAME_PARAMETER` in the
`unconverted-parameters` reference — settle that first, or you will attach the
checkout's threshold to the search.

What the conversion did with the numbers, so you can check it: LoadRunner
states an SLA ceiling in **seconds** and OctoPerf holds milliseconds, so
13 becomes 13000, and the alarm is the range **above** it. Severity is
critical, because a LoadRunner SLA passes or fails and a warning would
soften a verdict the customer set. The condition is one occurrence: a
single measurement past the ceiling fails it.

**An entry with no `facts`** is a rule that did not convert, named by the
measurement it asked for. Three reasons:

- a **measurement** with no OctoPerf metric behind it — the throughput
  ones are the case to expect, and guessing a unit would arm the alarm by
  a factor nobody would notice;
- a **percentile** we do not compute. 80, 90, 95 and 99 convert; a
  scenario asking for a fiftieth is reported rather than served the
  ninetieth, because the number is the whole point of the rule;
- a **ceiling per range of running Vusers**. LoadRunner's complex-load
  rules let a threshold change as the load climbs, and an OctoPerf
  threshold does not vary with load. Pick the band that matters — usually
  the one covering the load the test actually reaches — and set it with
  `create_sla_monitor`.

## `WAN_EMULATION` — one of the four numbers crossed over

The Controller put an emulated network between a group and the server.
Every `.lrs` carries LoadRunner's whole library of locations — some
thirty, from `3G Busy` to `China to US EC` — so an entry here means a
group actually sat on one and the scenario had emulation switched on.

`facts` is a `LoadRunnerWanFacts` with the location's name, the group,
and all four numbers.

**What converted**: `downKbps`. The user profile is throttled to it — the
generated test limits JMeter's socket read rate — and the profile carries
the location's name, so it reads `3G Busy` rather than a number somebody
has to recognise.

**What did not**: the upload rate, the latency and the packet loss. There
is nothing on a profile to delay a packet by or to drop one with, and
folding them into the bandwidth would slow the test by an amount nobody
asked for — 200 milliseconds of latency is not a bandwidth.

So the question to put to whoever owns the test is whether a download
limit alone still measures what they were measuring. Two common answers:

- **Latency was the point.** A journey of forty small requests over a
  200 ms link spends eight seconds on round trips and almost nothing on
  bandwidth. Throttling the bytes reproduces none of that. Say so, and
  either accept that the test now measures the server rather than the
  link, or move the latency into the think times — which is a different
  test and should be labelled as one.
- **Bandwidth was the point.** A journey downloading images and bundles
  over 384 kbps is shaped by the rate, and the conversion is faithful
  enough. Check the page-asset behaviour while you are there — see the
  `downloadResources` note in the `check-what-came-through` reference — because a
  converted page may fetch a different set of assets and the rate limit makes that
  visible.

Packet loss has no equivalent at all and no approximation worth
proposing. If the test existed to measure behaviour under loss, say
plainly that the migration does not carry it.
