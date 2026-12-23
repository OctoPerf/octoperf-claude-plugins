---
name: octoperf-blazemeter-migration/references/load-profiles
description: Read when a BlazeMeter test has executions or overrideExecutions to turn into an OctoPerf scenario, to convert its duration strings, choose a ramp-up or stairs, and state the location and concurrency mappings.
---

# 8. Load profiles become scenarios

Stopping at the design leaves the user with Virtual Users and no way to
run them. The numbers are right there — use them.

A test's `executions[]` array (or `overrideExecutions[]` when the user
overrode the script's own thread groups) carries the load:

```json
{
  "concurrency": 20,
  "rampUp": "1m",
  "holdFor": "19m",
  "steps": 0,
  "locations": { "us-east-1": 20 },
  "executor": "jmeter"
}
```

`rampUp` and `holdFor` are **duration strings** (`"30s"`, `"1m"`,
`"2h"`); the OctoPerf tools take **seconds**. Convert, do not pass the
string through.

| BlazeMeter | OctoPerf tool |
|---|---|
| `steps` absent, `0` or `1` | `create_scenario_ramp_up` — `users`, `rampUpSec`, `holdForSec` |
| `steps` > 1 | `create_scenario_stairs` — the same plus `stepCount` |

BlazeMeter has no ramp-down, so `create_scenario_ramp_up_down` never
comes from a migration — only from a user asking for one.

Two mappings that are not one-to-one, and that you must state rather
than guess:

- **Locations.** BlazeMeter's `us-east-1` is a BlazeMeter region, not an
  OctoPerf one. Call `list_docker_providers_by_workspace` and
  `list_public_docker_providers`, show the
  user the providers and locations they actually have, and let them
  choose. An unknown location does not stop the tool: the scenario is saved, and
  `blockingErrors` names the locations the provider does offer; the launch refuses it
  until it is fixed.
- **Concurrency.** BlazeMeter's `concurrency` is per location and is
  split across them; OctoPerf's `users` applies to **each** user
  profile, so the total is `users × virtualUserIds.size()`. If you
  spread one BlazeMeter test over several OctoPerf locations, divide.
  Show the arithmetic and the resulting total.

`configuration.plugins.thresholds` holds the test's failure criteria.
They do not convert — rebuild them as an OctoPerf SLA profile with
`octoperf-sla` if the user wants them, and list them in the report
either way.
