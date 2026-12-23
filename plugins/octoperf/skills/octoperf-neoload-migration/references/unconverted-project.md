---
name: octoperf-neoload-migration/references/unconverted-project
description: Read when the unconverted list reports a MONITOR, SLA_PROFILE, SLA_THRESHOLD, MISSING_DATA_FILE, UNKNOWN_ELEMENT or CONVERSION_FAILED entry, to recreate the monitor, the SLA, the data file or the element the importer left behind.
---

# Unconverted project items

## `MISSING_DATA_FILE` — upload it

Something in the project reads a file the archive did not carry, and
`upload_project_file` puts it back under the name `facts.filename` gives.
Two cases reach here:

- **a CSV variable** pointing at a filename that never came. Almost
  always the consequence of uploading `config.zip` instead of the
  project folder;
- **a file a multipart request posted**. NeoLoad keeps what a recording
  uploaded under `recorded-resources/`, which an uploaded project folder
  carries and NeoLoad's own export does not — so this reaches the list only
  for a project exported rather than zipped. The file part is already in the
  request under the right name, so uploading a file under that name is all
  it takes. Ask what the endpoint expects — an image, a CSV — because the
  original bytes are gone.

## `MONITOR` — recreate the host, then match the selection

Reported, never created, and not for want of trying: a monitor's counter
tree is computed by the load generator rather than the backend, and
creating one probes the target and refuses to persist a monitor it
cannot collect from. An import runs far from the monitored machine, long
after the test, with no agent named anywhere in the project. You are the
one who can do this, because you can ask.

The facts carry everything the project knew:

```json
{
  "@type": "NeoLoadMonitorFacts",
  "monitor": "MySQL", "connector": "mysql", "noEquivalent": false,
  "host": "db.example.com", "port": "3306", "login": "root",
  "intervalMs": 5000, "passwordEncrypted": true,
  "counters": [
    {"name": "Connections/ aborted clients", "unit": "connections/s",
     "alarms": [{"minimum": "5.0", "maximum": "", "duration": "30",
                 "durationKind": "SECONDS", "severity": "WARNING",
                 "comment": "High number of aborted connections"}]},
    {"name": "IO Requests/ bytes sent", "unit": "kbytes/s", "alarms": []}
  ]
}
```

Counter names hold slashes and spaces, and an alarm is a range, a
duration and a grade rather than a phrase — which is why both travel
whole. Never reassemble either from text.

Work it in three steps, and stop after the first if the user has no
agent for that host — a monitor cannot be created ahead of one.

1. **Create it** with the tool matching `monitor`: `create_mysql_monitor`,
   `create_linux_monitor`, `create_apache_httpd_monitor`,
   `create_tomcat_monitor`, `create_prometheus_monitor`,
   `create_generic_jmx_monitor`. Ask for the credentials when
   `passwordEncrypted` is true — the archive never carries a usable one.
   Creation fails outright on an unreachable target, which is the answer,
   not an obstacle: fix the host or the credentials before going on.
2. **Match the selection** with `update_monitor_counters` against
   `counters[].name`. Creation selects the type's defaults, which are not
   the same set NeoLoad had.
3. **Set only the thresholds that differ**, from `counters[].alarms`,
   with `set_monitor_thresholds`. An empty `minimum` or `maximum` is an
   open bound — `minimum: "5.0"` with an empty maximum is "over 5.0";
   `durationKind` is `SECONDS` or `OCCURRENCES`. Check first with
   `get_monitor_counters`: our stock thresholds are frequently NeoLoad's
   own, down to the numbers — both warn over five aborted MySQL
   connections a second across thirty seconds — and re-setting what is
   already there earns nothing.

An empty `monitor` means there is nothing to create, and `noEquivalent`
says which of the two cases it is. **True** — a connector we know and
have no monitor for, `dynatrace` or `datadog`: say so and move on, do not
substitute a different monitor. **False** — a connector the importer does
not know: `connector` is NeoLoad's own name for it, so look for a
matching `create_*_monitor` yourself and tell the user when there is
none.

NeoLoad's own controller statistics — user load, throughput — travel in
a connection block too, and are deliberately left out of this list:
OctoPerf reports them natively.

## `SLA_PROFILE` — the profile exists, point it at something

The import creates the profile and its thresholds; what it does not do
is decide what they measure. OctoPerf scopes an SLA by **where an
`SLAProfileAction` sits in the Virtual User tree**, so planting one is a
measurement decision rather than a mechanical step — which is why it is
left to you.

The facts name the `profile`, how many `metrics` it watches and how many
`alarms` those come to — one metric graded warning and critical is one
metric and two alarms — and `boundTo`, the elements NeoLoad measured it
on.

NeoLoad binds a profile to an element rather than to a population, so
those names are containers and Virtual Users. Add the action **inside**
each named container to measure what the original measured; add it once
at the end of a Virtual User to measure the whole of it. `patch_virtual_user`
plants it, and `get_sla_profile` / `list_sla_profiles` find the id.

A name matching a Virtual User is a binding on one of the three sequences
of a user path. Those carry no name of their own in NeoLoad and read as the
Virtual User they became here, so what was measured is the whole of the
sequence rather than a container inside it.

When `boundTo` is **empty**, the binding was switched off on every
element. That is worth repeating to the user
rather than fixing silently: the original checked nothing, so anywhere
you attach it is new behaviour, not restored behaviour. It is the common
case — across fourteen public NeoLoad projects, not one has a working
binding.

## `SLA_THRESHOLD` — state this one by hand

The rest of its profile converted; this line did not, because no
OctoPerf metric states it without guessing. `facts.profile` names the
profile it belongs to and `facts.identifier` the metric NeoLoad asked
for. Two cases land here:

- **throughput** — we hold bytes per second and NeoLoad's unit could not
  be established from any real project. Ask which unit the original used,
  then add `THROUGHPUT_RATE` or `THROUGHPUT_TOTAL`.
- **a percentile we do not compute** — NeoLoad names the one it wants and
  we hold the 80th, 90th, 95th and 99th. A project asking for anything
  else lands here rather than being served the nearest one. Ask what to
  substitute; do not pick for them.

Add them with `patch_sla_profile` to the profile that was already
created, rather than creating a second one. `list_sla_threshold_defaults`
gives sensible bands if the original value turns out to be unusable.

**Everything else already converted, in milliseconds.** NeoLoad states a
response time in seconds and OctoPerf holds milliseconds, so the import
scales them; do not scale them again. Percentiles included: the import
reads the one NeoLoad named and falls back to the 90th, which is
NeoLoad's own default, when the project names none.

## `UNKNOWN_ELEMENT` — read the tag

An empty container named after a NeoLoad element the importer does not
know. No facts: `tag` is the whole of what is known.

`variable-modifier-action` is the one to expect, and it becomes a one-line
`JSR223Action` calling `vars.put`. A tag with a converter of its own never
reaches here — `wait-until-action` has one, and reports itself under
`WAIT_UNTIL` in the `unconverted-logic` reference — so an entry naming a
tag this skill covers elsewhere means the converter threw rather than
that the tag is unknown; read `CONVERSION_FAILED` in that case.

Inside an `assertions` block the same marker appears as a **disabled**
`ResponseAssertion` named `[NeoLoad] <tag> to rebuild`.
Two of those have a known meaning and no OctoPerf equivalent, because
OctoPerf checks them per run rather than per request:

- `assertion-duration` — the response had to arrive within `duration`
  milliseconds;
- `assertion-size` — the response size had to satisfy `operator` against
  `size`.

Recreate the first as an SLA profile on response time (see
`octoperf-sla`) and delete the marker. For anything else under
`assertions`, nothing in the marker says what was being checked: ask
what the request is supposed to return, then rewrite or delete it.

## `CONVERSION_FAILED` — the importer broke on this one

Not a construct without an equivalent: a converter claimed the element
and then threw. The import carried on rather than failing the project,
which is why one bad element does not cost you the other nine hundred.

What is left behind depends on what failed. An **action** leaves an empty
container named `[NeoLoad] <tag> failed to convert`, like any other marker,
so you have the spot. A **variable** leaves nothing — there is no tree to
plant it in — and every `${…}` reference to it stays pointing at a name
nothing defines. That second case is the one you cannot afford to skim
past: nothing in the tree will remind you of it.

`facts.failure` carries the exception. Read it before assuming the project
is at fault: a malformed project and a shape the importer does not expect
look the same from here, and the second is a bug worth reporting rather
than working around.

The `marker` names the element that failed — for a variable, the name
every `${…}` reference still points at, because the references were
rewritten before the conversion broke. Rebuild it with the matching typed
tool (`create_csv_variable`, `create_constant_variable`, …) under that
exact name and they resolve again.
