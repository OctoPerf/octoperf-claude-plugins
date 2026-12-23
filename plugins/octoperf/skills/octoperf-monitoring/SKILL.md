---
name: octoperf-monitoring
description: Use when monitoring servers during an OctoPerf load test — OS, database, web/app server, JMX, Prometheus, New Relic or SLA monitors. Triggers on "monitor my servers during the test", "add a database monitor", "watch CPU/memory on the target", "why does my monitor collect nothing", "add a threshold on a counter". Covers picking an UP agent that reaches the target, the one create_* tool per monitor type, the create-then-configure counter loop (list_monitor_applications → preview_monitor_counters → update_monitor_counters), folders, thresholds and the synchronous connection check. Also covers the project's APM integrations (W3C Trace Context, Dynatrace, AppDynamics, Instana) and the APM_NOT_PROPAGATED warning. Requires the OctoPerf MCP server.
---

# Monitoring — watch servers during a load test

Collect infrastructure metrics (OS, database, web/app server, JMX, Prometheus,
New Relic, SLA) **while a scenario runs**, so a slow or failing test can be tied
to what the monitored systems were doing. Read this before creating or
configuring a monitor.

## Mental model

- A **monitor** (`MonitorConnection`) watches **one external target** — a Linux
  host, a database, nginx/Tomcat, a JMX endpoint, … — during runs of a
  **project**'s scenarios. Monitors are **project-scoped**.
- A monitor runs **through an agent**: the agent opens the connection (SSH /
  JDBC / JMX / HTTP) to the target and samples counters. **Agents are
  workspace-scoped** — pick one from the workspace that owns the monitor's
  project.
- **Reachability is the whole point**: the chosen agent must be able to reach
  the target (same network, DNS, ports). For a Linux host the agent often runs
  *on* that host (SSH to `localhost`); for a database it must reach the JDBC
  endpoint. An agent that can't reach the target only produces connection
  errors — that is what `check_monitor_connection` catches.
- Credentials are **write-only**: they are sent when creating a monitor and are
  never returned by `get_monitor` / `list_monitors_by_project`.

## How a monitor fits a run (why it matters)

You don't attach a monitor to a scenario — it's automatic:

- Every **ENABLED** monitor of the project is collected on **every** scenario
  run of that project (disable one with `update_monitor` to exclude it from runs
  without deleting it). There is no per-scenario wiring.
- Most monitors ship with **default counters and default thresholds**; a
  breached threshold raises a **monitoring alarm** during the run. The SLA
  monitor is the same mechanism applied to the test's *own* metrics (response
  time, error rate) — perf alerts while the test runs.
- The values and alarms show up in the bench **report** (live and final). Read them
  with `get_report_monitors_table_values` (one row per connection of the run: its
  counters, its alarm count, the worst severity; `top` caps the rows), `get_report_threshold_alarms`
  (each breach), `get_report_textual_monitors` (string-valued counters), and the
  generic `get_report_*_values` tools for the numeric curves.
- **The load generators' own counters are not in that table**: the `Host (…)`, `JVM (…)`
  and `K6 Runtime (…)` connections a run creates for each injector are read with
  `get_report_load_generators_values` on the report's `LoadGeneratorsChartReportItem`
  (`perInjector: true` names the injector behind a peak; `buckets`, e.g. 60, caps the points
  of a long run's series).
- **Adding a monitoring chart to a report is an MCP move too**, not a UI-only one:
  `patch_bench_report` accepts a `LineChartReportItem` whose metric is
  `{id: MONITORING, type: NUMBER_COUNTER}` filtered on `connectionName` and
  `counterPath` — both are tag values `get_report_monitors_table_values` hands back
  ready to use. See `octoperf://skills/report-item-editing`.

So the useful loop is: create + enable a monitor → run the scenario →
read its counters/alarms in the report.

An enabled monitor whose counters carry thresholds is half of what the scenario page
calls **Pass Criteria** — the other half being the SLA profiles its Virtual Users
carry. `octoperf://skills/scenario-composition` says what the step covers and how to
read the ones a test already has.

## Pick an agent first

`list_workspace_agents(workspaceId)` lists the workspace's agents with their
`state`. **Only an `UP` agent can run a monitor.** Remember the project↔workspace
gap: pass the workspace that owns the monitor's project, then keep the UP agents
that can reach your target. (`list_provider_agents(providerId)` is the
provider-scoped equivalent from the on-premise skill.)

## Create a monitor — one tool per type

Each type has its own `create_*_monitor` tool that takes the connection details
and returns the created monitor:

- **`create_linux_monitor`** — SSH host + username + password *or* sshPrivateKey.
- **`create_postgres_monitor` / `create_mysql_monitor` /
  `create_oracle_monitor`** — a JDBC url + credentials. **SQL Server is not in
  this group**: see `create_sqlserver_monitor` below.
- **`create_mongodb_monitor`** — host/port/database (+ optional credentials).
- **`create_nginx_monitor` / `create_apache_httpd_monitor` /
  `create_lighttpd_monitor`** — a status-page url (stub_status / mod_status).
- **`create_prometheus_monitor`** — a `/metrics` url.
- **`create_generic_jmx_monitor`** — a full JMX service url; **`create_tomcat_monitor`**
  — host + JMX-RMI port (+ domain, default `Catalina`); **`create_jmeter_monitor`
  / `create_iis_monitor` / `create_windows_monitor` / `create_sqlserver_monitor`**
  — host + JMX-RMI port. IIS, Windows and **SQL Server** read Windows performance
  counters through the OctoPerf Windows/JMX bridge installed on the target host
  (typically port 1099) — SQL Server is *not* monitored over JDBC.
- **`create_newrelic_monitor`** — New Relic REST API url + api key.
- **`create_sla_monitor`** — a self-contained monitor of the *test's own*
  per-request metrics (times, errors, percentage counters with pass/fail
  thresholds). No target, no settings — just an agent. Independent of the
  Design-side SLA profiles.

Creating contacts the agent to validate the connection and discover a sensible
**default** counter set, so it takes a few seconds and fails with the real
connection error if the agent can't reach the target.

## Configure counters & applications (create-then-configure)

[octoperf://skills/monitoring/references/counters-and-applications](references/counters-and-applications.md)
read it when a monitor collects no counter, or when its applications and counters must be chosen:
the four types that select nothing by default, the three tools that discover and select them,
and the patterns that narrow a large tree.

## Organize the counters into folders

[octoperf://skills/monitoring/references/counter-folders](references/counter-folders.md)
read it when the counters of a monitor must be filed into named folders:
the `organize_monitor_counters` groups syntax, the first-match rule that places each counter,
and how a pattern matches a counter already filed.

## Add thresholds

A counter without a threshold is a curve somebody has to eyeball. With one, a run
raises a **threshold alarm** in the report. Most types seed sensible defaults at
discovery (Linux, Postgres, Oracle, MySQL, MongoDB, IIS, Windows, httpd, lighttpd,
SQL Server) — the ones that cannot are exactly Prometheus and generic JMX, because
no table of limits can exist for arbitrary metric names. That is where knowing
what a metric *means* pays off.

**`set_monitor_thresholds(monitorId, thresholds)`** takes a JSON array:

```json
[{"counters": ["process_open_fds"],
  "name": "Descriptors near the limit",
  "severity": "CRITICAL",
  "above": 80,
  "occurrences": 3}]
```

- `counters` — paths or `"*"` patterns, matched by counter name as well as by full
  path (see
  `octoperf://skills/monitoring/references/counter-folders`), so a folder layout
  never gets in the way.
- `name` — what the alarm says when it fires, **100 characters at most** (longer
  is rejected). Write it for a reader who did not pick the counters, but keep it a
  label rather than a sentence: it names the alarm in the monitor tree and is
  printed on every report chart carrying it.
- `severity` — `WARNING` or `CRITICAL` (`PASSED` exists for a range that means
  healthy).
- the range, **exactly one** of `above` (at or above), `below` (at or below) or
  `between: [min, max]` (both bounds included). **The range is the state to be
  warned about**, not the healthy one: the alarm holds while the value sits inside
  it. `above: 80` on a percentage means "warn from 80% up". `between` also takes
  the range `get_monitor_counters` reads back — `{"lowerEndpoint": 4,
  "lowerBoundType": "CLOSED", "upperEndpoint": 8, "upperBoundType": "OPEN"}` for
  `[4, 8)` — a missing bound type meaning `CLOSED`.
- `occurrences` (default 1) consecutive collections the value must stay in range,
  or `seconds` instead — not both. A single occurrence alarms on the first
  collected value in range, which is noisy on a spiky counter.

A threshold already carrying the same name on a counter is **replaced**, so
re-sending a set tunes it instead of piling up duplicates. It fails without
writing anything when a pattern matches none of the collected counters. Like the folder grouping of
`octoperf://skills/monitoring/references/counter-folders`, it changes
neither the selection nor the tree's shape, and never contacts the agent.

Confirm the limits with the user before setting them — a wrong limit is noise in
every future report, and it overwrites a same-named threshold they may have tuned
themselves.

## Read back what a monitor collects

`get_monitor_counters(monitorId, patterns?)` is the **read side** of
`update_monitor_counters`, `organize_monitor_counters` and `set_monitor_thresholds`,
which all write into the persisted tree. It returns each collected
counter under its curated path, with its name, description, unit and thresholds —
and each threshold in the shape `set_monitor_thresholds` accepts, so reading one,
changing a number and re-sending it is the way to tune alerting. Never contacts the
agent, so it is fast; capped at 200 counters with `truncated` saying so.

**`between` comes back as a range, bound types included.** Several types seed a
warning range whose upper bound is *exclusive* — `[4, 8)` for "high", with a
separate critical at `8`, so a value of exactly 8 raises the critical alone. It
reads back with `"upperBoundType": "OPEN"`, and re-sending it as read keeps it
exclusive; rewriting it as `between: [4, 8]` makes it inclusive, and both alarms
then fire at 8.

**Do not reach for `preview_monitor_counters` for this.** The two answer different
questions: preview re-discovers from the agent to show what the target *could*
expose, so it reports the type's default thresholds rather than the user's and
carries no description or unit at all. An empty `get_monitor_counters` is the
plainest possible statement that a monitor is a silent no-op.

## Check a monitor

`check_monitor_connection(monitorId)` asks the agent to open the connection and
authenticate. It is **synchronous** (it waits for the agent, up to ~60s) and
returns `{reachable, message}`: `reachable=true` when the agent reached the
target with valid credentials, otherwise `reachable=false` with the agent's
error in `message`. Use it to troubleshoot a monitor that is not collecting data
(wrong host/port, bad credentials, or the agent cannot reach the target's
network).

## Manage

- **`list_monitors_by_project(projectId)`** / **`get_monitor(monitorId)`** —
  inspect (secret-free: type, agent, target, enabled, tags).
- **`update_monitor(monitorId, …)`** — rename, enable/disable, retag, or
  re-point to another (reachable, UP) agent. Does not touch the counter
  selection — use `update_monitor_counters` for that.
- **`delete_monitor(monitorId)`** — DESTRUCTIVE; confirm first. Past runs'
  recorded values are unaffected.

## APM integrations belong to the project

An APM integration (`list_apm_integrations`, `create_apm_integration`, `update_apm_integration`,
`delete_apm_integration`) belongs to the project and applies to every scenario of it: a scenario
has none of its own. A project holds at most one integration of each kind.

[octoperf://skills/monitoring/references/apm-integrations](references/apm-integrations.md)
read it when a project gets an integration: the headers each kind adds, the engines and hosts that
send them, what `tracesPerSecond` and `domains` change, and the `APM_NOT_PROPAGATED` warning.

To find why a slow request of a run is slow in these traces, read `octoperf://skills/apm-trace-investigation`.

## Typical workflows

- **Simple OS/DB monitor**: pick a UP agent that reaches the target →
  `create_linux_monitor` / `create_postgres_monitor` → (optionally)
  `check_monitor_connection` → done (defaults are fine).
- **Tomcat / app-server monitor**: `create_tomcat_monitor` (base) →
  `list_monitor_applications` (the webapps) → `preview_monitor_counters` with the
  chosen webapp(s) → `update_monitor_counters` to keep them. Without this the
  monitor watches only the JVM/global counters.
- **Refine a Linux monitor**: create → `list_monitor_applications` (disks / NICs
  / processes) → `preview_monitor_counters(applications=[…])` →
  `update_monitor_counters` with the counter paths to keep.
