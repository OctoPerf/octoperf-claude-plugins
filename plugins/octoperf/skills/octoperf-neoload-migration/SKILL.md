---
name: octoperf-neoload-migration
description: Use when migrating a NeoLoad project to OctoPerf. Triggers on "migrate from NeoLoad", "import my NeoLoad project", "convert a .nlp project", "we're leaving Neotys/Tricentis NeoLoad", "can OctoPerf read config.zip". Decides first whether the project is worth migrating, imports what converts mechanically, then finishes by hand the constructs that have no OctoPerf equivalent — protocol plugin requests, NeoLoad JavaScript, Advanced Actions, try/catch, fork, list and password variables, XPath assertions, monitors. Requires the OctoPerf MCP server.
---

# OctoPerf — NeoLoad migration

`import_neoload_virtual_user` does the mechanical part: it rebuilds the
Virtual Users, HTTP servers, variables, data files and scenarios. It
deliberately stops short of what has no OctoPerf equivalent, and hands
back everything it left undone in the response's `unconverted` list —
usually as a **named marker** planted in the tree. This skill is what
turns that list into a test that runs.

Work in this order. Skipping the first step is how migrations get
committed to and then abandoned.

## 1. Decide before you import

Call `analyze_neoload_project` and read `portability` before anything
else:

| Verdict | What it means | What to do |
|---|---|---|
| `MECHANICAL` | Plain HTTP throughout | Import; expect it to run nearly as-is |
| `ASSISTED` | HTTP plus scripts or control flow | Import, then work the `unconverted` list |
| `MOSTLY_MANUAL` | Protocol plugins outnumber HTTP requests | **Say so before importing** |
| `EMPTY` | No request, no script, no Advanced Action: nothing to convert | **Say so**: the project or the Virtual User holds nothing |

`MOSTLY_MANUAL` is not a difficulty rating, it is a different project.
A NeoLoad plugin request (Oracle Forms, AMF, GWT, Siebel, RTMP,
Hessian) carries a proprietary dialog encoded in base64, not an HTTP
body — there is nothing to translate, and no tool on either side can
invent it. The traffic has to be recorded again against the live
application. Tell the user the count from `plugins` and let them decide;
importing first and discovering it later wastes their time and yours.

The per-user `virtualUsers` breakdown matters just as much: a project
can be `MOSTLY_MANUAL` overall while three of its ten users are pure
HTTP. Migrate those, and leave the rest.

A verdict of `MOSTLY_MANUAL` on a Virtual User with **no requests at
all** is an Advanced Action, not a protocol plugin: those weigh in the
verdict too, because an APM connector or a Selenium launcher converts no
better than an AMF dialog does. `customActions` on the breakdown says how
many.

Then read `unconverted`, which the assessment carries as well. Nothing has
been planted anywhere at this point, so the `marker` of every entry is
empty and the `facts` are what identify the element.

The elements of the tree come with a `NeoLoadElementFacts` naming one — an
Advanced Action by the plugin it calls rather than by the name the step was
given. That is enough to say whether the step is a launcher to drop or a
helper worth porting, which are very different answers to give before
promising anything. What an import never touches carries its own shape
instead: a `MONITOR` a `NeoLoadMonitorFacts` with the host and its counters,
an `SLA_PROFILE` a `NeoLoadSlaProfileFacts` with what NeoLoad measured. Read
`@type` first, as everywhere else in the list. The same list names the
`ENCRYPTED_VARIABLE` passwords you will have to ask for.

## 2. Import

`import_neoload_virtual_user` takes the whole project folder zipped, or
its `config.zip` alone. **Prefer the full folder** — `config.zip` holds
only the three XML documents, so a bare upload arrives without recorded
request bodies, without the JavaScript sources, and without the CSV and
TXT files backing the file variables. You will be reconstructing all of
them by hand otherwise.

Pass `providerId` to bring the scenarios in: one of the workspace's own,
from `list_docker_providers_by_workspace`, or a public one every
workspace can run on, from `list_public_docker_providers`. Without it the Virtual
Users are created alone: a NeoLoad scenario names load generators by
hostname, which says nothing about an OctoPerf provider, so there is
nothing sensible to default to.

The iteration pacing goes with them. NeoLoad paces the Actions container
of the Virtual User; OctoPerf paces the user profile that runs it, so a
project imported without `providerId` loses the pacing along with the
scenarios — and the users then loop as fast as the server answers, which
is a different test. Import again with a provider rather than adding the
pacing by hand.

## 3. Work the `unconverted` list

`unconverted` is the whole of the manual work — the import merges into
it what conversion hit and what it never touches, so it is the only list
you need.

An entry is data, not prose. It carries a `kind` — which construct it
is — and, for most kinds, a `facts` object holding the values the
importer had: a plugin name, a counter, an expression, a timeout. **This
skill is where the explanation lives**: find the reference the table below names for the
`kind`, and it tells you what happened and what to do; the `facts`
tell you with what. Nothing in the response asks to be read as English,
and nothing in it should be parsed as such.

`facts` is polymorphic and names its own shape in a `@type` property, so
one `kind` can hand over different shapes — a `GENERATED_VARIABLE` is a
`NeoLoadSqlFacts` when NeoLoad filled it from a database and a
`NeoLoadQueueFacts` when it drew from a queue. Read `@type` before the
fields. An entry with no `facts` at all is a kind whose reference needs no
values from the project: the reference alone is the instruction.

Most entries also name a `marker` — the exact action name planted in the
tree — and the `virtualUser` holding it. Find it with
`get_virtual_user`, rewrite it with `patch_virtual_user` against
`octoperf://schema/vu`.

An entry with an empty `marker` had nothing planted for it, because it
was never inside a Virtual User to begin with: a monitored host, an SLA
profile. Those are rebuilt with the typed tools rather than patched — or,
for an SLA profile, already exist and are waiting to be pointed at what
they measure.

Work from the list, not from the tree. A `[NeoLoad] …` name is not by
itself something to fix — `[NeoLoad] start next iteration` and
`[NeoLoad] stop virtual user` are working Groovy actions the converter
named that way. If a name is not in `unconverted`, leave it.

Take them in this order; the later ones are cheap and the first is
sometimes a reason to stop.

For each code an import reports, read the reference its row names before acting on it:

| Code | Reference |
|---|---|
| `HTTP_PUSH` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `MEDIA_STREAM` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `SOAP_ENVELOPE` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `PLUGIN_REQUEST` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `JAVASCRIPT_ACTION` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `TRY_CATCH` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `FORK` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `CUSTOM_ACTION` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `ENCRYPTED_VARIABLE` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `CONTAINER_EXECUTION` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `SWITCH_FALL_THROUGH` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `RENDEZVOUS_POLICY` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `SERVER_CREDENTIALS` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `GENERATED_VARIABLE` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `WAIT_UNTIL` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `PREDEFINED_VARIABLE` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `SERIALIZED_VARIABLE` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `MISSING_DATA_FILE` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `BINARY_BODY` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `WEBSOCKET_PUSH` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `MONITOR` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `SLA_PROFILE` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `SLA_THRESHOLD` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `XPATH_ASSERTION` | [octoperf://skills/neoload-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `STOP_VIRTUAL_USER` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `USER_PATH_SEQUENCE` | [octoperf://skills/neoload-migration/references/unconverted-logic](references/unconverted-logic.md) |
| `UNKNOWN_ELEMENT` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `CONVERSION_FAILED` | [octoperf://skills/neoload-migration/references/unconverted-project](references/unconverted-project.md) |
| `CORRELATION_CANDIDATE` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |
| `COLUMN_MAPPING` | [octoperf://skills/neoload-migration/references/unconverted-variables](references/unconverted-variables.md) |

## 4. Check what came through, not just what did not

[octoperf://skills/neoload-migration/references/check-what-came-through](references/check-what-came-through.md): read it
once the `unconverted` list is worked and before validating, to check what the import
converted without a report.

## 5. Validate

Run `validate_virtual_user` before anything else. On a project of any
size the first validation will be red, and that is expected: use
`octoperf-validation-triage` to group the failures, and
`octoperf-auto-correlation` for the session tokens NeoLoad correlated
with its own extractors and OctoPerf now needs its own rules for.

Do not run a scenario until one Virtual User validates clean —
`run_scenario` burns credits.

## Related skills

- `octoperf-validation-triage` — the first validation run will need it.
- `octoperf-auto-correlation` — for the dynamic values that break on replay.
- `octoperf-scenario-composition` — for Set Up / Tear Down and load shapes.
- `octoperf-monitoring` — for rebuilding the monitored hosts.
- `octoperf-sla` — for the thresholds.
