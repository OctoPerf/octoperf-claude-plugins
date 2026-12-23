---
name: octoperf-k6-scripting/references/declared-load
description: Read when importing a K6 script whose options declare their own load (scenarios, stages, vus, duration, iterations) and turning it into an OctoPerf scenario with create_scenario_from_k6_options, to build the options by k6 inspect or by hand and report each unconverted kind.
---

# Importing a script that declares its own load

`import_k6_virtual_user` stores the `options` as written, and the run drops the load half of
them. So right after the import, turn that half into the scenario with
`create_scenario_from_k6_options` — the backend converts it, never guess it by hand:

1. **With `k6` installed**, run on the user's machine, where the script belongs:
   ```
   k6 inspect --execution-requirements <entrypoint>
   ```
   and pass the JSON it prints on stdout as `options`, untouched, with the entrypoint's file name as
   `entrypointFileName` — the profiles run that script, whose exported functions `exec` names. The flag is not
   optional:
   it makes K6 derive `scenarios` from the `vus` / `duration` / `iterations` / `stages`
   shortcuts, and `scenarios` is the only field the tool reads. Without it, a script using the
   shortcuts comes back as `NO_SCENARIOS`.
2. **Without `k6`**, transcribe the script's `options` into that shape yourself — one entry per
   scenario under `scenarios`, the shortcuts written as the scenario K6 derives from them:
   `vus` + `duration` → `{"executor": "constant-vus", "vus": …, "duration": …}`, `stages` →
   `{"executor": "ramping-vus", "startVUs": <vus>, "stages": […]}` (`startVUs` only when the script sets
   `vus`), `vus` + `iterations` → `{"executor": "shared-iterations", "vus": …, "iterations": …}`. Durations
   are strings (`"30s"`, `"1m30s"`); leave out what the script leaves to the K6 default — no count below zero.

Each K6 scenario becomes one profile named after it, running its `exec` function with its `env`
and `gracefulStop`, on the `providerId` and `location` you pass: the workspace's own from
`list_docker_providers_by_workspace`, or a public one from `list_public_docker_providers`.
Then report every `unconverted`
entry, by `kind`; its `outcome` says what became of the scenario — `NOT_CONVERTED` (no profile),
`APPROXIMATED` or `IGNORED` (the profile runs, without that setting):

| `kind` | What happened | What to tell the user |
|---|---|---|
| `NO_SCENARIOS` | nothing was read | re-run `k6 inspect` **with** `--execution-requirements` |
| `OPEN_MODEL` | no profile for this scenario | `constant-arrival-rate` / `ramping-arrival-rate` target a rate, an OctoPerf profile a number of concurrent users. Name the rate and let them pick a user count — then `create_scenario_ramp_up` or `patch_scenario`. Never turn a rate into users silently |
| `UNKNOWN_EXECUTOR` | no profile for this scenario | the executor does not exist in K6 2.x (`externally-controlled` among them): ask what load they meant |
| `SHARED_ITERATIONS` | approximated | K6 shares one stock of iterations, a fast VU taking more; the profile gives each VU the stock divided by the VUs, rounded up. Say it as an approximation |
| `START_TIME_WITH_ITERATIONS` | `startTime` dropped | an iteration-based profile starts with the test |
| `GRACEFUL_RAMP_DOWN` | dropped | OctoPerf lets each VU a ramp-down removes finish its current iteration, then holds it, and the test lasts what the scenario announces |
| `SCENARIO_TAGS` | dropped | the samples carry OctoPerf's tags |

A scenario without `gracefulStop` or `gracefulRampDown` gets OctoPerf's zero rather than K6's 30
seconds, silently: only an explicit non-zero `gracefulRampDown` is reported. `octoperf://skills/scenario-composition` covers editing the profiles
afterwards.

Say the rest plainly, once: the script's `vus`, `duration`, `iterations`, `stages` and
`scenarios` are ignored at run time — `sanity_check_virtual_user` warns about the same thing — so
after the import the scenario is the only place the load lives: offer to remove them from the script, which
clears the warning.
