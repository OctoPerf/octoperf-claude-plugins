---
name: octoperf-gatling-migration/references/load-profile
description: Read when you rebuild a Gatling simulation's injection steps as the load of an OctoPerf scenario, whether open or closed, with their rates and user counts before you set the numbers.
---

# 2. Rebuild the load first

The load decides the shape of the script, so read it before writing a line of JavaScript. OctoPerf runs a
**closed** load — a number of concurrent virtual users — and K6 runs it with an executor OctoPerf generates from the
scenario (`octoperf://skills/k6-scripting`). Gatling's injection steps split in two:

| Gatling | Model | K6 scenario (`options.scenarios`) |
|---|---|---|
| `constantConcurrentUsers(n).during(d)` | closed | `{"executor": "constant-vus", "vus": n, "duration": d}` |
| `rampConcurrentUsers(a).to(b).during(d)` | closed | `{"executor": "ramping-vus", "startVUs": a, "stages": [{"duration": d, "target": b}]}` |
| `atOnceUsers(n)`, `rampUsers(n).during(d)` | **open** | depends on the scenario — see below |
| `constantUsersPerSec(r)`, `rampUsersPerSec(a).to(b)`, `stressPeakUsers(n)`, `incrementUsersPerSec(…)` | **open** | depends on the scenario — see below |
| `nothingFor(d)` | — | a stage holding the current target for `d`, or a `startTime` on the next scenario |

**An open step injects users that run the scenario once and leave.** Whether that is a closed load in disguise
depends on the scenario, not on the step — which is why the assessment reports every open step as
`OPEN_MODEL_INJECTION` and leaves the call to you:

1. **The scenario loops for a time** — `during(5.minutes) { … }`, `forever { … }`, `asLongAs(…) { … }` wrapping the
   whole chain. Each injected user then *is* a virtual user for the length of the loop: `atOnceUsers(n)` is `n`
   concurrent users, `rampUsers(n).during(r)` a ramp to `n` over `r`. Convert to `ramping-vus`, the loop becoming
   the K6 iteration (the body of the exported function) and its length the scenario's duration.
2. **The scenario is one journey and ends** — the true open model: a rate of arrivals. K6 has
   `constant-arrival-rate` / `ramping-arrival-rate`, but **OctoPerf does not run them yet** —
   `create_scenario_from_k6_options` reports them `OPEN_MODEL` and creates no profile. Rebuild it as a closed load
   by Little's law: concurrent users ≈ arrival rate × duration of one journey, each user looping the journey. Take
   the duration from a validation run (section 5, *Import, scenario, validation*), not
   from a guess, and **tell the user this is an approximation** — a
   closed load slows its arrivals down when the system slows down, an open one does not. Read the rate off the
   step: `rampUsers(n).during(d)` spreads `n` arrivals evenly, a rate of `n / d`. `atOnceUsers(n)` is a burst, and
   its closed twin is exact: `{"executor": "per-vu-iterations", "vus": n, "iterations": 1}`. And when the journey
   outlasts the ramp — `rampUsers(100).during(60 s)` over a 97 s journey — nobody has left when the last user
   arrives: the load is a closed ramp to `n` over the ramp, held for the rest of one journey, with the `gracefulStop`
   of a journey, so each VU runs its one journey — `stages: [{60s → 100}, {37s → 100}]`, `gracefulStop: "97s"`.

Never turn a rate into a user count silently. Write the numbers in the report: the Gatling step, the journey
duration you measured, the user count you derived. Then check them against each other: the closed load must run
about as many journeys as Gatling injects users. `constantUsersPerSec(3).during(5 s)` injects 15 users; with a
journey of 2.3 s measured by the validation, 3 × 2.3 ≈ 7 users looping for 5 s run 7 × 5 / 2.3 ≈ 15 journeys —
`{"executor": "constant-vus", "vus": 7, "duration": "5s"}`.

**A short journey needs pacing.** Rounded up to a whole user, Little's law overshoots whenever rate × journey is
below one or two: `constantUsersPerSec(10)` over a one-request journey of a few milliseconds is 0.05 users, one user
looping without a pause sends hundreds of requests a second, not ten. Take `ceil(rate × journey)` users and pace each
iteration to `users / rate` seconds — sleep what is left of it after the journey — with the pace in a constant
variable (`PACE_SECONDS`) the user can tune. Read the rate back in the validation log: `http_reqs` per second is the
arrival rate the closed load reproduces — and `iterations` per second the journeys, when a journey sends several.

**The journey has to be measured against the system under test.** Validated against a mock or a staging server
answering in a millisecond, a journey looks far shorter than it runs in production, and the user count derived from
it far too small: a paced user cannot keep its pace once one journey outlasts it. Keep a margin — twice the users,
each paced twice as long, gives the same rate — and say which target the duration was measured on.

An `injectOpen` of several steps runs them one after the other: one K6 scenario per step, all running the same
function, each with a `startTime` at the end of the step before — `atOnceUsers` takes no time, `nothingFor(d)` is
only that delay. Set each scenario's `gracefulStop` to the journey duration: a Gatling user injected before the end
finishes its journey, a K6 iteration still running at the end is cut unless the stop leaves it time.

A `setUp` built over a list — `urls.map { url -> scn.inject(…).protocols(http.baseUrl(url)) }`, one population per
server — is one K6 scenario per entry, all running the same function, each passing its URL in the scenario's `env`
(`"env": {"PELIAS_URL": "…"}`), which the script reads as `__ENV`.

A load read from properties — `simulation.users.count = 1` — is the author's default, often a smoke test: convert it,
and ask for the numbers of the run the user has in mind.

`andThen` chains scenarios: give each later one a `startTime` equal to the end of the one before
(`SEQUENTIAL_SCENARIOS`). `maxDuration(d)` caps the run: make it the scenarios' duration.

Each Gatling `scenario(…)` of the `setUp` becomes one K6 scenario, each running its own exported function through
`exec` — one script, one function per Gatling scenario.
