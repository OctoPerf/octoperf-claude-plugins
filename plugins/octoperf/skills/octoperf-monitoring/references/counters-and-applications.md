---
name: octoperf-monitoring/references/counters-and-applications
description: Read when a monitor collects nothing or its applications and counters must be chosen, to see which types select nothing by default, which applications a monitor offers, and how list_monitor_applications, preview_monitor_counters and update_monitor_counters discover and select them.
---

# Configure counters & applications (create-then-configure)

Creation auto-selects reasonable **default** counters for most types — enough for
OS / DB / SLA monitors. Two things can still leave a monitor collecting nothing:

**Four types auto-select NOTHING at all.** `create_prometheus_monitor`,
`create_jmeter_monitor`, `create_newrelic_monitor` and
`create_generic_jmx_monitor` ship no default rules, because their counter set is
defined by the target (arbitrary Prometheus metric names, an arbitrary MBean tree,
a New Relic account's metrics) rather than by the type. The monitor is created
**enabled, reachable, and collecting zero counters** — it simply never appears in
the report. For these four, `preview_monitor_counters` +
`update_monitor_counters` is a **required step**, not a refinement. On a target
exposing hundreds of counters the short path is `preview_monitor_counters` → read
its `groups` → `update_monitor_counters` with a few family patterns
(`"prometheus_tsdb_*"`), no need to enumerate every metric name.

Creation **runs the type's connection check first and persists nothing when it
fails**, so a monitor that exists is one the agent could actually collect from. That
check is stricter than opening a session: a Linux host answers over SSH and still
hands back its 44 standard counters while missing the `sysstat` package it needs to
collect any of them, and that now fails the creation instead of producing a monitor
that never reports.

Read `selectedCounterCount` on the creation result: **zero means the monitor is a
silent no-op.** `discoveredCounterCount` tells you which problem you have — a
non-zero discovery against a zero selection means the selection step is missing,
while a zero discovery means the target answered but exposed nothing usable.

**Application selection is mandatory for some types**: a Tomcat monitor collects
nothing useful until you pick the **webapp(s)** to watch. Applications are the
disks / network interfaces / processes of a Linux host, or the webapps of a Tomcat
server, …

Configure any existing monitor (this even works post-creation, which the web UI
does not offer) with three tools:

1. **`list_monitor_applications(monitorId)`** → the applications the monitor can
   collect counters for (`{type, name}`): a Tomcat server's webapps, a Linux
   host's disks / NICs / processes, a Windows or IIS host's CPUs / disks / NICs /
   processes, a SQL Server's databases / locks / plan caches. Empty for the types
   with no application step (JDBC databases, HTTP, Prometheus, generic JMX, SLA) —
   an empty list means there is no application to pick, **not** that there is
   nothing left to do: Prometheus and generic JMX still need the counter step
   below, more than any other type. The list can be large (e.g. every process on a
   host) — filter it to what the user actually wants.
2. **`preview_monitor_counters(monitorId, applications?, patterns?)`** → the
   counter tree flattened to **slash-joined paths**
   (`"Network Interfaces / eno1 / Sent Bytes"`) each with `selectedByDefault`
   (the type's default) and `selected` (what this monitor collects **now** — use
   it to read back the current selection, or to make an incremental change:
   re-send the still-`selected` paths plus/minus your edit). Pass the application
   names you chose to include their counters (required to see e.g. a Tomcat
   webapp's or a specific NIC's counters). **Narrow a large tree with
   `patterns`** — `"*"` wildcards matched case-insensitively against the whole
   path (`"prometheus_tsdb_*"`, `"*eno1*"`). The list is capped at 200 paths:
   past that `truncated` is true and `groups` returns one ready-to-use pattern
   per counter family with its path count, so a Prometheus endpoint exposing
   hundreds of metrics answers with a handful of families to walk instead of a
   wall of names. The paths the monitor **currently collects are never dropped by
   the cap**, so the `selected` flags always describe the whole selection and an
   incremental edit stays safe on a truncated list.
3. **`update_monitor_counters(monitorId, applications?, counterPaths?)`** →
   replace the collected counters with the chosen paths. **A folder path keeps
   its whole subtree** (including thresholds), so `"Network Interfaces / eno1"`
   keeps every eno1 counter. `counterPaths` accepts the same `"*"` patterns, so
   `["prometheus_tsdb_*", "go_memstats_*"]` selects two whole families without
   echoing every path — and it **fails instead of emptying the monitor** when
   nothing matches. Omit `counterPaths` to reset to the type's default selection.
   DESTRUCTIVE — it replaces the current selection.

   **A counter that stays selected keeps what the agent cannot rediscover**: its
   thresholds, the folder the user filed it under, its renamed name and edited
   description. The counter tree is the user's to organize — discovery only seeds
   it — so re-running this on a monitor someone has curated in the UI is safe.
   Counters you leave out are still removed, with their thresholds: send the
   still-`selected` paths plus/minus your edit, not just your edit.

Select by **path** (names), not by id — the backend regenerates counter ids on
every discovery. Because selection is a flat named list, choose by *intent*
("keep CPU %, memory %, and all eno1 counters") and let a pattern carry that
intent rather than trying to walk a tree path by path. Note process names are not
unique (many `java`) — selecting one by name includes all of them.
