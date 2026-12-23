---
name: octoperf-katalon-migration
description: "Use when migrating a Katalon Studio project to OctoPerf. Triggers on \"migrate from Katalon\", \"import my Katalon project\", \"turn our Katalon tests into a load test\", \"can OctoPerf read a .prj\". Decides first which test cases are worth a load test, imports what converts mechanically (Web Service test cases as HTTP Virtual Users, Web UI test cases as Playwright Virtual Users), then finishes by hand what has no OctoPerf equivalent, kind by kind. Requires the OctoPerf MCP server."
---

# OctoPerf — Katalon Studio migration

`import_katalon_virtual_user` does the mechanical part. Web Service test
cases become HTTP Virtual Users, Web UI test cases become Playwright Virtual
Users, with the HTTP servers, the profile variables and the data files they
use. It deliberately stops short of what has no OctoPerf equivalent and
hands everything it left undone back in `assessment.unconverted`. This skill
is what turns that list into a load test that runs.

A Katalon project is a **functional** test suite: each test case checks
that one feature works for one user. A load test replays a few business
journeys for many users at once. Keep that difference in mind at every
step: much of what a Katalon project holds — reporting hooks, retries,
screenshots, checks of every label on a page — is right for a functional
suite and dead weight under load.

Work in this order.

## 1. Decide before you import

Call `analyze_katalon_project` with the zipped project and read the answer
before anything else. Its shape, and every `kind` an entry can carry, is
`octoperf://schema/katalon-assessment`.

**`testCases` gives the route of each test case**, which decides what the
import makes of it:

| Route | What the import does |
|---|---|
| `WEB_SERVICE` | An HTTP Virtual User: each request object sent becomes an HTTP action |
| `MIXED` | A Playwright Virtual User, as `WEB_UI`: the browser steps and the requests sent become one spec, each request through `page.request` and its checks as `expect` |
| `WEB_UI` | A Playwright Virtual User: the test case becomes a spec written in TypeScript |
| `MOBILE`, `WINDOWS` | Nothing: no OctoPerf test drives a mobile or a desktop application |
| `BDD` | Nothing: a Cucumber feature runs through step definitions that only Katalon executes |
| `NONE` | Nothing: the test case calls neither a Web Service nor a WebUI keyword |

Each test case also carries `convertedSteps` and `unconvertedSteps`: the
ratio says how much of it you will write by hand.

**`portability` is the verdict on the whole project** — `MECHANICAL`,
`ASSISTED`, `MOSTLY_MANUAL` or `EMPTY`. `MECHANICAL` means nothing is
left to translate: at most secrets to set, data rows to supply as a CSV
and a profile cache size to set to 0; the mobile, Windows and Cucumber
parts no load test runs do not lower it. The per-test-case counts say
how much of each test case you will write by hand.

**`profiles` lists the execution profiles** the project holds. The import and
the assessment convert with the default one unless `profile` names another:
pass one of those names to `analyze_katalon_project` and to
`import_katalon_virtual_user`, and the conversion takes that profile's
GlobalVariable values. The MCP tools do not check the name: an unknown one is
refused when the archive is POSTed, with a 400 that lists the profiles the
project has. An entry `GLOBAL_IN_OTHER_PROFILE` in `unconverted` names the
profile that declares a global the scripts read: call
`analyze_katalon_project` again with that `profile`.

Then **choose the test cases with the user**. Ask which journeys matter
under load — sign in, search, add to cart, check out — and import those.
Name the mobile and Windows test cases (`MOBILE_TEST_CASE`,
`WINDOWS_TEST_CASE`) and the Cucumber features (`BDD_FEATURE`) out loud:
they do not come across, and the user should hear it now rather than find
them missing later.

Read `unconverted` too. Nothing is planted anywhere yet; each entry names
its `path` in the project, its `line` (`0` for the whole file) and a
`detail`, usually the source line itself.

## 2. Import

Zip the Katalon Studio project folder whole — the folder holding the
`.prj` file — one project per archive. Call `import_katalon_virtual_user`
and POST the archive to the URL it returns. A 4xx naming a file count means
the archive holds more than an import reads: zip it again without the
build output and the reports. Pass `profile` with a name from `profiles` to
import with that profile instead of the default; an unknown one is refused
as in section 1.

**One Virtual User per test suite, and one per test case no suite runs and
no other test case calls.** A suite's test cases run in its order; its data
bindings become CSV variables. A Web UI Virtual User holds one spec per test
case; a test case it calls with `callTestCase` and each custom keyword it
uses become functions written in the spec, and the `@BeforeTestCase`
and `@AfterTestCase` listeners its `Setup` and `Teardown` steps. A function
several specs reach is copied into each of them (section 3). A test case
only called by others runs inside its callers; the assessment's
`testCases[].callers` names them.

**A file a test uploads comes across too.** A `WebUI.uploadFile` step and a
file part of a multipart request are converted: the import saves each upload
the archive holds in the project under its base name. One the archive lacks
is a `FILE_TO_PROVIDE` entry in `unconverted`, to provide before the run.

**Pass `providerId` to get a scenario**: one of the workspace's own, from
`list_docker_providers_by_workspace`, or a public one, from
`list_public_docker_providers`. The import then creates one scenario named
after the Katalon project, with one profile per Virtual User: **one user,
one iteration** — a first run to check the import, not a load test. Set the
load afterwards, once every Virtual User validates.

Two things about that scenario:

- **Its HTTP profiles run without cache.** Katalon sends every request
  uncached; an OctoPerf profile keeps a browser cache by default, and a GET
  sent twice in an iteration would come back `304` without a body, breaking
  whatever reads it. Without a provider, no scenario is created: give the
  profiles you create yourself a cache size of 0 (`HTTP_CACHE` lists the
  Virtual Users that need it).
- **Each Playwright profile counts as real-browser users.** A scenario of
  four Web UI Virtual Users needs four in the subscription; a plan allowing
  one refuses to run it. Check with `get_scenario_matching_plans` before
  promising a run, and drop profiles from the scenario if you have to.

## 3. Where the manual work is

The response holds `virtualUsers`, `scenarios` and `assessment`.
**`assessment.unconverted` is the whole of the manual work.** An entry is
data: its `kind` says which construct it is, `path` and `line` where it was
in the project, `detail` what it said. The reference each `kind` links
below says what to do.

Each entry also left a mark where it belongs:

- **In an HTTP Virtual User**, an empty container named
  `[Katalon] <path> L<line> to rebuild`, at the place of the step. Find it
  with `get_virtual_user`, rebuild its content with `patch_virtual_user`
  against `octoperf://schema/vu`, then delete the container.
- **In a Playwright spec**, a comment
  `// [UNCONVERTED] <KIND>: <source line>` at the place of the statement.
  The spec is the `script` of a child of the Virtual User: read it with
  `get_virtual_user`, write the TypeScript in place of the comment and send
  the new script with `patch_virtual_user`.
  **A comment that assigned a local variable is rewritten first**: the lines
  below still use that variable, converted, and fail on `undefined` until it
  holds its value — a locator for an element, `page` for a driver.

  **A keyword's or a called test case's function is copied into every spec
  that reaches it**: `unconverted` lists its entry once, but each copy carries
  the marker. Search each spec of the imported Virtual Users for the marker
  `// [UNCONVERTED] <KIND>: <source>` and fix every copy.

Every element of a Virtual User needs an `id`: `patch_virtual_user` refuses
one without it.

Work from the list, not from the tree or the spec: if a line is not in
`unconverted`, it converted.

| Kind | Read |
|---|---|
| `GROOVY_CODE` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `ASSERTION` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `XPATH_CHECK` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `DYNAMIC_JSON_PATH` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `RESPONSE_PARSING` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `CONTROL_FLOW` | [octoperf://skills/katalon-migration/references/unconverted-code](references/unconverted-code.md) |
| `DYNAMIC_TEST_OBJECT` | [octoperf://skills/katalon-migration/references/unconverted-test-objects](references/unconverted-test-objects.md) |
| `MISSING_TEST_OBJECT` | [octoperf://skills/katalon-migration/references/unconverted-test-objects](references/unconverted-test-objects.md) |
| `BROWSER_KEYWORD` | [octoperf://skills/katalon-migration/references/unconverted-test-objects](references/unconverted-test-objects.md) |
| `FRAME_ELEMENT` | [octoperf://skills/katalon-migration/references/unconverted-test-objects](references/unconverted-test-objects.md) |
| `ENCRYPTED_TEXT` | [octoperf://skills/katalon-migration/references/unconverted-secrets](references/unconverted-secrets.md) |
| `PROTECTED_VARIABLE` | [octoperf://skills/katalon-migration/references/unconverted-secrets](references/unconverted-secrets.md) |
| `SECRET_TO_SET` | [octoperf://skills/katalon-migration/references/unconverted-secrets](references/unconverted-secrets.md) |
| `RUNTIME_VALUE` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `UNRESOLVED_SERVER` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `UNSUPPORTED_BODY` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `REQUEST_OBJECT_API` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `REQUEST_TIMEOUT` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `BROWSER_ONLY_STEP` | [octoperf://skills/katalon-migration/references/unconverted-test-objects](references/unconverted-test-objects.md) |
| `UNRESOLVED_CALL` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `DATA_FROM_DATABASE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `DATA_OUTSIDE_PROJECT` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `DATA_MISSING` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `DATA_ITERATION` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `FILE_TO_PROVIDE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `UPLOAD_NAME_TAKEN` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `GLOBAL_IN_OTHER_PROFILE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `HTTP_CACHE` | [octoperf://skills/katalon-migration/references/unconverted-requests](references/unconverted-requests.md) |
| `SUITE_LISTENER` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `BDD_FEATURE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `MOBILE_TEST_CASE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `WINDOWS_TEST_CASE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `UNREADABLE_FILE` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |
| `UNREADABLE_SCRIPT` | [octoperf://skills/katalon-migration/references/unconverted-project](references/unconverted-project.md) |

## 4. Check what came through, not just what did not

[octoperf://skills/katalon-migration/references/check-what-came-through](references/check-what-came-through.md): read it once the unconverted list is worked and before validating, to check what the import converted without a report.

## 5. Validate

Run `validate_virtual_user` on each Virtual User before anything else. The
first run is often red: use `octoperf-validation-triage` to group the
failures, and `octoperf-auto-correlation` for the session tokens a Web
Service test case read from a response by hand. A Playwright validation
keeps its trace: read the failed step there before changing the spec.

Then run the scenario the import created, one user and one iteration
(`sanity_check_scenario`, then `run_scenario`), before setting a real load
with `update_user_profile`. `run_scenario` burns credits: confirm with the
user first.

## Related skills

- `octoperf-validation-triage` — the first validation will need it.
- `octoperf-auto-correlation` — for the dynamic values that break on replay.
- `octoperf-scenario-composition` — for load shapes and Set Up / Tear Down.
- `octoperf-real-browser-probe` — for a Playwright Virtual User measuring a
  page while HTTP Virtual Users carry the load.
