---
name: octoperf-gatling-migration
description: 'Use when migrating Gatling simulations (Java, Scala or Kotlin) to OctoPerf. Triggers on "migrate from Gatling", "convert my Gatling simulation", "import a Gatling project", "can OctoPerf run my Gatling scripts", "we''re leaving Gatling". Decides first whether the project is worth migrating, then rewrites each simulation as a K6 Virtual User and its injection profile as an OctoPerf scenario, and treats by hand what has no K6 counterpart: open-model injection, session code, XPath, embedded resources, non-HTTP protocols, libraries the project imports. Requires the OctoPerf MCP server.'
---

# OctoPerf — Gatling migration

OctoPerf does not run Gatling. A Gatling simulation becomes a **K6 Virtual User**: you rewrite its scenario in
JavaScript, and its injection profile becomes an OctoPerf scenario. The DSLs are close — a request, a check, a
feeder, a loop each have a K6 counterpart — so most of the rewrite is mechanical, and the customer gains what Gatling
OSS keeps back: connect time, TLS handshake, TTFB and bytes per request.

`analyze_gatling_project` reads the project without writing anything and tells you what does **not** cross over on
its own, by source and line. There is no Gatling import tool: you write the K6 files, import them with
`import_k6_virtual_user`, turn the load into a scenario with `create_scenario_from_k6_options`, and validate.

**Read `octoperf://skills/k6-scripting` first.** It holds what a K6 script on OctoPerf may and may not do — `__ENV`
and `./octoperf.js`, CSV variables split per injector, reserved file names. This skill says how to get there from
Gatling; that one says where "there" is.

The conversion is **one-shot**: the K6 Virtual User becomes an OctoPerf asset and the Gatling project goes on living
elsewhere. Say so before starting — re-running the conversion after the customer edits their simulation would
overwrite whatever was finished by hand.

## 1. Decide before you convert

Zip the Gatling project folder whole — simulations, the helpers they import, `resources/` with feeders and body
templates, any `.proto` — call `analyze_gatling_project`, and POST the zip to the URL it returns. Nothing is
written to the project. Read `portability` first:

| Verdict | What it means | What to do |
|---|---|---|
| `MECHANICAL` | Plain HTTP, closed load, nothing to translate by hand | Convert; expect it to validate nearly as-is |
| `ASSISTED` | Everything has a K6 counterpart, some of it to write by hand: session code, open injection, checks K6 lacks | Convert, then work the `unconverted` list |
| `MOSTLY_MANUAL` | A protocol with no K6 extension (JMS, MQTT, AMQP), or a library the upload does not carry | **Say so before converting** |
| `EMPTY` | No HTTP request, and nothing left by hand but the shape of the load (injection, throttling, sequence, global assertions) | **Say so**: the upload is missing its simulations |

`MOSTLY_MANUAL` is not a harder `ASSISTED`. A simulation that signs its requests with the customer's own crypto
library, or sends JMS messages, has a part no rewrite of the DSL reaches. Name the `EXTERNAL_DEPENDENCY` and
`NON_HTTP_PROTOCOL` entries and let the user decide.

Then read the rest of the answer:

- `languages` — Java, Scala or Kotlin. Scala projects older than Gatling 3.7 write the Expression Language as
  `${name}`, newer ones as `#{name}`; both convert the same way.
- `simulations` — one entry per concrete `Simulation` class, with the requests and the **injection steps** of its
  source, of the abstract base it extends and of the helpers they import — a project often builds its scenarios and
  its load in helper objects. This is the load you will rebuild in
  `octoperf://skills/gatling-migration/references/load-profile`; the `inventory` counts the whole
  project.
- `inventory` — requests, checks, extractors (`saveAs`), feeders, pauses, loops, conditions, session functions. They
  count what the sources **write**, not what a run sends: a helper method building a request —
  `req(name, url)` — is one request however many times the scenario calls it. Count the requests in the scenario.
- `unconverted` — every construct with no K6 counterpart, with `source`, `line` and the line itself in `excerpt`
  (line `0` for an import). `octoperf://schema/gatling-assessment` is the vocabulary.

A project holding several simulations is several Virtual Users. Ask which ones to migrate before rewriting all of
them — example projects often repeat one journey with a request more or less, and the fullest one covers the rest.

## 2. Rebuild the load first

[octoperf://skills/gatling-migration/references/load-profile](references/load-profile.md): read it
when you rebuild a simulation's injection steps as a scenario's load, before you set its numbers.

## 3. Rewrite the scenario

The rewrite writes one K6 file per simulation: an exported function per Gatling scenario, a
`default` export that calls the main one, and the helpers in further `.js` files. A table turns
each Gatling call into its K6 form, from requests and checks to loops and switches. It also covers
what a failed extraction or check does in K6. Feeders and protocols are in the reference.

[octoperf://skills/gatling-migration/references/scenario-rewrite](references/scenario-rewrite.md):
read it when you write a simulation's K6 file: the call-by-call table, its feeders and
the protocols it can use.

## 4. Work the `unconverted` list

[octoperf://skills/gatling-migration/references/unconverted](references/unconverted.md): read it
for each item the lexical scan or the rewrite could not carry over, before you act on it.

## 5. Import, scenario, validation

1. **Variables first.** `list_variables`, then create what the script reads: `create_constant_variable` for the base
   URL and plain settings, `create_secret_variable` for credentials, `upload_project_file` + `create_csv_variable` for
   each feeder, `upload_project_file` for each body template.
2. **Import.** `import_k6_virtual_user`, every file of the Virtual User in one request, then `describe_virtual_user`
   for the id and the link.
3. **Check.** `sanity_check_virtual_user` — zero credits. Fix every ERROR: a reserved name, a file named like a
   project file (the body templates are project files), a CSV name built at run time.
4. **Validate.** `validate_virtual_user`, poll `get_virtual_user_validation`, and read the K6 log with
   `list_bench_result_files` + `read_bench_result_file_lines` when a request fails. `octoperf://skills/validation-triage`
   groups the failures. The first run on a real project is rarely green: a GJSON path written as JSONPath, a CSV
   column named differently, a header the protocol block set once for every request.
5. **Scenario.** `create_scenario_from_k6_options` with the script's `options` in the shape of
   `k6 inspect --execution-requirements` — `{"scenarios": {…}}`, one entry per K6 scenario of
   `octoperf://skills/gatling-migration/references/load-profile` — the entrypoint's
   file name, and the provider and location to run on — the workspace's own from `list_docker_providers_by_workspace`,
   or a public one from `list_public_docker_providers`. Report every `unconverted` entry it returns
   (`octoperf://skills/k6-scripting`): an `OPEN_MODEL` there means an arrival-rate executor
   slipped through `octoperf://skills/gatling-migration/references/load-profile`.

Present the result as **converted and validated**, never as converted: the requests that replayed green, the checks
that passed, and the list of what was left out or approximated — the open injection rebuilt as users, the
resources not fetched, the assertions moved to thresholds. Do not run the scenario until the Virtual User validates
clean — `run_scenario` burns credits.

## Related skills

- `octoperf-k6-scripting` — what a K6 script on OctoPerf can reach: `__ENV`, `./octoperf.js`, CSV variables, reserved
  names. Read it before writing the first file.
- `octoperf-scenario-composition` — editing the profiles `create_scenario_from_k6_options` created, the K6 engine
  settings (`rps`, `exec`, graceful stop).
- `octoperf-validation-triage` — the first validation will need it.
- `octoperf-sla` — for the Gatling assertions moved to an SLA profile.
