---
name: octoperf-loadrunner-migration
description: 'Use when migrating a LoadRunner script or Controller scenario to OctoPerf. Triggers on "migrate from LoadRunner", "import my VuGen script", "convert a .usr script", "import an .lrs scenario", "we''re leaving Micro Focus/OpenText LoadRunner", "can OctoPerf read a LoadRunner script". Decides first whether the script is worth migrating, imports what converts mechanically — including the load shape a .lrs describes — then finishes by hand what has no OctoPerf equivalent: hand-written C, conditions reading C locals, recorded cookies, parameterised servers, load generators, non-HTTP protocols. Requires the OctoPerf MCP server.'
---

# OctoPerf — LoadRunner migration

`import_loadrunner_virtual_user` does the mechanical part: the requests —
`web_rest` included, whose headers are written inside the call rather
than before it — the transactions, the extractors and checks, the
headers, the think times, the `.prm` parameters with their `.dat` files uploaded, and the
parameters the script writes with `lr_save_string` and `lr_save_datetime`,
and the credentials `web_set_user` puts on a server. Given a provider it
also reads the `.lrs` — each Controller group becomes a user profile
carrying the load its schedule describes. It deliberately
stops short of what has no OctoPerf equivalent, and hands back everything
it left undone in the response's `unconverted` list, some of it as a
**named marker** planted in the tree. This skill is what turns that list
into a test that runs.

Work in this order. Skipping the first step is how migrations get
committed to and then abandoned.

## 1. Decide before you import

Call `analyze_loadrunner_project` and read `portability` before anything
else:

| Verdict | What it means | What to do |
|---|---|---|
| `MECHANICAL` | Plain HTTP throughout | Import; expect it to run nearly as-is |
| `ASSISTED` | HTTP plus C helpers or control flow | Import, then work the `unconverted` list |
| `MOSTLY_MANUAL` | The C outweighs the requests | **Say so before importing** |
| `EMPTY` | No call at all: there is nothing to convert | **Say so**: the upload is missing its script |

`MOSTLY_MANUAL` is not a difficulty rating, it is a different script. A
VuGen `.c` is C: an author is free to build a whole framework in it, and
plenty have. In the reference corpus of 276 published scripts, 120 come
out `MOSTLY_MANUAL`, and they are not near misses — they are scripts
whose calls are `getenv`, `sprintf`, `strtok` and the author's own
`wi_*` helpers, branching on a `rc` returned by another of their own
functions. Nothing in that converts, because nothing in it is a request.

**A script can be `QTWeb` and send nothing at all.** Check `inventory`,
not the protocol: a script with 99 calls and no pages is a framework.
Importing it produces a tree of markers and no traffic, which reads as a
broken importer and is not one.

Then read `protocols`. A `TruClientWeb`, `DevWeb`, `Web2UI`, `SapGui`,
`RTE` or `RDP` script is reported rather than converted, and the import
creates no Virtual User for it at all — see `UNSUPPORTED_PROTOCOL`
below. Tell the user the count and let them decide; importing first and
discovering it later wastes their time and yours.

The per-script `scripts` breakdown matters as much as the verdict. An
upload can be `MOSTLY_MANUAL` overall while three of its six scripts are
plain HTTP. Migrate those and leave the rest.

`recordingLevel` on each script tells you what the tree will look like
before you see it. `HTML` means VuGen recorded user actions — one step
per click, resources implicit, and every URL recovered from the `data/`
snapshots. `HTTP` means it recorded requests — every asset its own step.
The same journey recorded both ways gives very different trees, and
neither is wrong.

Finally read `unconverted`, which the assessment carries too. Nothing
has been planted at this point, so the `marker` of every entry is empty;
the `kind`, the `script` and the `line` are what identify the piece.
`octoperf://schema/loadrunner-assessment` is the full vocabulary — every
kind, and the facts each carries.

## 2. Import

`import_loadrunner_virtual_user` takes the **whole script folder**
zipped. Not the `Action.c`.

`data/` is not optional. A script recorded at the HTML level carries no
URLs of its own: `web_link("Text=FI-SW-01", "Snapshot=t71.inf")` says
"click the thing labelled FI-SW-01 on whatever page you are on", and the
only record of which request that produced is `data/t71.inf`. Without
it, every click imports as a request against the entry page — the script
appears to convert and replays as one page fetched six times.

Zip the folder with its `.usr`, its `.c` sources, `default.cfg`,
`default.usp`, the `.prm` and the `.dat` files it names, and `data/`.
Leave out the replay results (`result1/`), `data.zip`, `data/http.db/`
(VuGen's snapshot database — the largest in the corpus holds 1630 files an
import never reads) and the replay logs (`output.txt`, `mdrv.log`).
`pre_cci.c` and `combined_*.c` are dropped by the reader
whether you send them or not: the first declares every LoadRunner
function the script *could* call, so counting it turns nine real calls
into a hundred and five.

Several script folders in one archive are fine — each becomes its own
Virtual Users.

**Send the `.lrs` too, and pass a provider.** A Controller scenario
becomes an OctoPerf scenario only when `providerId` is given: each group
becomes a user profile carrying the load its schedule describes, and a
profile has to say where it runs. Without a provider the `.lrs` is read
for the assessment and no scenario is created — which is the right call
when you only want the traffic.

The provider is yours to choose. A `.lrs` names its load generators by
hostname, and a hostname says nothing about a region — see
`LOAD_GENERATOR`.

## 3. Work the `unconverted` list

`unconverted` is the whole of the manual work — the import merges into
it what conversion hit and what it never touches, so it is the only list
you need.

An entry is data, not prose. It carries a `kind` — which construct it
is — the `script` and the `action` it was in, the `line` of the `.c` it
sat on, and for some kinds a `facts` object holding the values the
importer had. **This skill is where the explanation lives**: find the
reference the table below names for the `kind`, and it tells you what happened and
what to do; the `facts` tell you with what.

The `line` is what makes an entry actionable. A customer holding a
two-thousand-line `Action.c` needs it, and the `script` alongside it —
a project of six scripts has six `Action.c` files.

`facts` is polymorphic and names its own shape in a `@type` property, so
read `@type` before the fields. An entry with no `facts` at all is a
kind whose reference needs no values from the project: the reference alone
is the instruction.

Some entries also name a `marker`, and a marker is a promise: a node of
**exactly** that name is in the tree. Find it with `get_virtual_user`,
rewrite it with `patch_virtual_user` against `octoperf://schema/vu`.

An empty `marker` is the ordinary case, and it says something too: the
work is not a step in a tree at all. A variable to fill, a server to
point at an environment, a parameter a `.prm` declares, an iteration
count that belongs to a user profile — searching a tree for those wastes
a pass over it. Work those from the `kind`, the `script` and the `line`.
The kinds that do plant one are `CUSTOM_C_CODE`,
`UNSUPPORTED_FUNCTION`, the protocol kinds, `CONVERSION_FAILED`,
`MISSING_SNAPSHOT`, `LOOP_BOUND_NOT_LITERAL`, `RENDEZVOUS_POLICY` and
`SCRIPT_SEQUENCE` — the last one naming a Virtual User rather than an
action.

Work from the list, not from the tree. A `[LoadRunner] …` name is not by
itself something to fix. If a name is not in `unconverted`, leave it.

Take them in this order; the later ones are cheap and the first is
sometimes a reason to stop.

For each code an import reports, read the reference its row names before acting on it:

| Code | Reference |
|---|---|
| `UNSUPPORTED_PROTOCOL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `SOCKET_PROTOCOL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `SAP_PROTOCOL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `RDP_PROTOCOL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `TERMINAL_PROTOCOL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `CUSTOM_C_CODE` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `UNSUPPORTED_FUNCTION` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `THINK_TIME_NOT_LITERAL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `CONDITION_NOT_SUPPORTED` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `LOOP_BOUND_NOT_LITERAL` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `CONTROL_FLOW` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `PARAMETERISED_SERVER` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `RECORDED_COOKIE` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `MISSING_SNAPSHOT` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `MISSING_DATA_FILE` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `MISSING_SCRIPT` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `PARAMETER_TYPE` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `SCRIPT_SEQUENCE` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `ITERATION_COUNT` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `RENDEZVOUS_POLICY` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `SCENARIO_TYPE` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `SCHEDULED_START` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `SCHEDULE_DURATION` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `LOAD_GENERATOR` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `ITERATION_PACING` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `SAVED_PARAMETER` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `STEP_NAME_PARAMETER` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `SLA_RULE` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `WAN_EMULATION` | [octoperf://skills/loadrunner-migration/references/unconverted-scenario](references/unconverted-scenario.md) |
| `DATE_PARAMETER` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `TRANSPORT_OPTION` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |
| `SERVER_AUTHORIZATION` | [octoperf://skills/loadrunner-migration/references/unconverted-parameters](references/unconverted-parameters.md) |
| `CONVERSION_FAILED` | [octoperf://skills/loadrunner-migration/references/unconverted-script](references/unconverted-script.md) |

## 4. Check what came through, not just what did not

[octoperf://skills/loadrunner-migration/references/check-what-came-through](references/check-what-came-through.md): read it
once the `unconverted` list is worked and before validating, to check what the import
converted without a report.

## 5. Validate

Run `validate_virtual_user` before anything else. On a script of any
size the first validation will be red, and that is expected: use
`octoperf-validation-triage` to group the failures, and
`octoperf-auto-correlation` for the session tokens VuGen correlated with
its own `web_reg_save_param` calls and for the ones it never correlated
at all.

A LoadRunner script that replayed green in VuGen can still fail here for
a reason that is neither tool's fault: the recording is old. Check the
dates in the recorded cookies and paths before hunting a conversion bug.

Do not run a scenario until one Virtual User validates clean —
`run_scenario` burns credits.

## Related skills

- `octoperf-validation-triage` — the first validation run will need it.
- `octoperf-auto-correlation` — for the session ids baked into recorded paths.
- `octoperf-scenario-composition` — for the Set Up / Tear Down the sequences become, and the load shape.
- `octoperf-bench-reports` — for reading the SLA profiles the import created once a run has data.
