---
name: octoperf-blazemeter-migration
description: Use when migrating BlazeMeter tests to OctoPerf. Triggers on "migrate from BlazeMeter", "import my BlazeMeter tests", "we're leaving BlazeMeter", "leaving Perforce", "bzm to octoperf", "convert my Taurus test". Inventories a BlazeMeter account, brings the JMeter and Taurus tests across as Virtual Users, rebuilds the data files and load profiles as OctoPerf scenarios, and reports what BlazeMeter holds that has no OctoPerf equivalent. The agent calls the BlazeMeter API itself with the user's own keys — OctoPerf servers never do. Requires the OctoPerf MCP server.
---

# OctoPerf — BlazeMeter migration

Unlike the NeoLoad and LoadRunner migrations, there is no OctoPerf
importer for BlazeMeter and there does not need to be one. A BlazeMeter
performance test *is* a JMeter `.jmx` plus its data files plus a load
profile — three things OctoPerf already reads. The whole migration is
orchestration, and this skill is the orchestrator.

**You make the BlazeMeter calls, not OctoPerf.** Read
[Before you start](#1-before-you-start) before the first request: this
is a rule about where the credentials live, not a deployment detail.

## 1. Before you start

### The keys stay with the user

BlazeMeter authenticates with an **API key id + secret** pair, sent as
HTTP Basic (`Authorization: Basic base64(id:secret)`). Ask the user for
theirs — Settings → API Keys in the BlazeMeter UI.

- Never echo a key back, never write one into a file you create, never
  put one in a URL you show. If the user points you at a file that
  already holds a key in clear, read it if you must, then say so and
  recommend rotating it.
- Never send a BlazeMeter key to OctoPerf. Nothing in the OctoPerf API
  takes one, and no OctoPerf tool should ever receive one.

OctoPerf's servers must never call `blazemeter.com`. Every BlazeMeter
request in this skill is made **by you**, on behalf of the user, with
the user's keys. What reaches OctoPerf is bytes: a `.jmx`, a `.csv`, a
scenario definition. Never a key, never a BlazeMeter URL for OctoPerf to
fetch.

### Say who is responsible

Before the first call, tell the user, in one sentence: their use of the
BlazeMeter API — including exporting and migrating their own data — is
governed by their own agreement with BlazeMeter/Perforce, and they
should confirm they are permitted to do it. OctoPerf is not affiliated
with BlazeMeter, and BlazeMeter is a trademark of Perforce Software.

Stop immediately, and tell the user, on `401`, `403` or `429`. Do not
retry around an authorization error and do not work around a rate
limit — a suspended account is a worse outcome than a slow migration.

### Claude.ai web needs two allowed domains

Presigned OctoPerf uploads already require `octoperf.com` in the
workspace **Domain allowlist**. This skill also reaches BlazeMeter, so
`blazemeter.com` must be added the same way (Organization Settings →
Capabilities → Domain allowlist). Without it the sandbox cannot reach
`a.blazemeter.com` and every step below fails on a network error, with
no useful message. On Claude Code CLI there is no allowlist.

## 2. Inventory first — write nothing

Skipping this step is how migrations get committed to and then
abandoned. Build the picture before creating anything in OctoPerf.

Base URL `https://a.blazemeter.com`. Paginate everything: pass
`skip` / `limit` with `limit=100` and keep going while the page comes
back full.

| Call | Gives you |
|---|---|
| `POST /api/v4/search` body `{"entity":"workspace","skip":0,"limit":100}` | the workspaces |
| `POST /api/v4/search` body `{"entity":"project","workspaceId":<id>,"skip":0,"limit":100}` | the projects **of that workspace** |
| `GET /api/v4/tests?projectId=<id>&platform=performance&skip=0&limit=100` | the tests |

**Scope the project search by workspace.** Without `workspaceId` the
search answers with the projects of the whole account, and walking that
same list once per workspace re-creates every project inside every
workspace — a cartesian product on any multi-workspace account.

### Read `configuration.scriptType` and give a verdict

Group the tests and tell the user what the account actually holds
before importing anything:

| `scriptType` | Verdict | Why |
|---|---|---|
| `jmeter` | **Mechanical** | The `.jmx` is what OctoPerf's JMeter importer already reads |
| `taurus` | **Assisted** | A YAML wrapper: mechanical when it points at a `.jmx`, hand-built when the requests are inline — see §7 |
| `selenium` | **Manual** | A Java/Python/C# project; OctoPerf runs Playwright or WebDriver VUs, which is a rewrite, not a conversion |
| `gatling`, `locust`, `grinder`, `pbench`, `siege`, `apiritif`, `nose`, `pytest`, `robot` | **Not migrated** | No OctoPerf equivalent — the traffic has to be rebuilt |

Count them and say the ratio out loud. An account that is nine tenths
Gatling is not a difficult migration, it is a different project, and
the user should hear that before you spend an afternoon on it.

Also flag, from the same listing, what a migration never touches:
`platform=functional` tests, multi-tests
(`GET /api/v4/multi-tests?projectId=`), mock services, API monitors,
private locations, historical reports and trends, and team members.
None of them come across. Say so now rather than at the end.

## 3. Create the OctoPerf side

Mirror the BlazeMeter hierarchy: one workspace per workspace, one
`DESIGN` project per project.

Reuse before creating — `list_workspaces` and
`list_projects_by_workspace` first, match on name, and only
`create_workspace` / `create_project` when nothing matches. Ask the
user before creating a second workspace with a name they already have.

## 4. Bring each test across

For one test id:

1. `GET /api/v4/tests/{testId}/files` → a list of `{name, link}`. The
   `link` is **pre-signed**: fetch it with no `Authorization` header at
   all. Sending Basic auth to it is what breaks this step.
2. The JMX is the entry whose `name` equals `configuration.filename`.
   Call `upload_jmx_virtual_user` for the project, POST the `.jmx`
   bytes to the presigned URL it returns, and read the Virtual User
   ids out of the response.
3. Every other file is a data file. `upload_project_file` per file,
   same presigned-POST pattern.
4. `describe_virtual_user` on each new id, to give the user the UI
   deep-link.

If `configuration.filename` names a file that is not in the listing,
the test is broken on the BlazeMeter side. Record it and move on —
do not fail the whole migration on one test.

**Report every failure.** A rejected JMX is easy to lose: nothing else
in the run will mention it, and a migration that reports nothing reads
as a migration that worked. Keep a running list; §10 prints it.

## 5. Shared folders

`configuration.plugins.sharedFolders` names the folders a test pulls
files from. For each one, `GET /api/v4/folders/{folderId}/files` and
upload the contents with `upload_project_file`.

Tell the user what this flattens: a BlazeMeter shared folder lives at
the **workspace** level and is referenced by many tests, while OctoPerf
project files live inside **one project**. Migrating N projects that
share a folder copies that folder N times, and they will drift apart
afterwards. Only migrate the folders actually referenced by a test.

## 6. Test data sets

[octoperf://skills/blazemeter-migration/references/test-data-sets](references/test-data-sets.md)
read it when a test has a `dependencies.data` model, or a CSV its JMX already declares, before
a variable or a data file is created: the three data cases and what each one needs.

## 7. Taurus tests

A `taurus` test's file is a YAML config. Fetch it like any other test
file and read it.

```yaml
execution:
- concurrency: 100
  ramp-up: 1m
  hold-for: 10m
  scenario: my-scenario
scenarios:
  my-scenario:
    script: my-test.jmx      # (a) points at a script
    requests:                # (b) requests declared inline
    - url: https://example.com/login
      method: POST
```

- **(a) `script:` naming a `.jmx`** — mechanical. The JMX is in the same
  test's file listing; take §4 from step 2.
- **(a) `script:` naming anything else** (`.py`, `.scala`, a Selenium
  project) — not migrated, report it.
- **(b) inline `requests:`** — build the VU yourself. For a flat list of
  URLs, `import_urls_virtual_user` with `DO_NOT_CRAWL` and `name` set to
  the test's name is the shortest path. Anything with bodies, extractors, assertions or `think-time`
  needs `patch_virtual_user` against `octoperf://schema/vu` afterwards.
  Say how much of it you rebuilt.

The `execution` block is also the load profile — the reference
`octoperf://skills/blazemeter-migration/references/load-profiles` reads it the same way it
reads a JMeter test's `executions`.

## 8. Load profiles become scenarios

[octoperf://skills/blazemeter-migration/references/load-profiles](references/load-profiles.md)
read it when a test's `executions` load must become an OctoPerf scenario: the duration conversion,
the ramp-up or stairs tool, and the location and concurrency mappings to state in the report.

## 9. Validate before declaring victory

An import that has never run is not a migration.

1. `sanity_check_virtual_user` on each new VU — it catches the variable
   collisions from `octoperf://skills/blazemeter-migration/references/test-data-sets`
   and the missing data files from §4.
2. `validate_virtual_user`. Expect the first run to be red on any real
   project.
3. `octoperf-validation-triage` to group the failures, then
   `octoperf-auto-correlation` for the session tokens and CSRF values
   BlazeMeter's JMeter script correlated with its own extractors.

Do not run a scenario until one Virtual User validates clean —
`run_scenario` burns credits.

## 10. Report what happened

Close with a table, one row per BlazeMeter test. This is the
deliverable.

| Test | Type | Result | Notes |
|---|---|---|---|
| Checkout load | `jmeter` | Migrated | 3 VUs, 2 data files, scenario `Checkout 20u` |
| Search API | `taurus` | Partial | Inline requests rebuilt; 2 assertions dropped |
| Mobile journey | `gatling` | Not migrated | No OctoPerf equivalent — re-record needed |

Then a short section per category left behind, with the count: the
non-JMeter script types, functional tests, multi-tests, mock services,
API monitors, private locations, thresholds, historical reports and
trends, team members and permissions. A user who reads "not migrated"
next to a number can decide what to do; a user who discovers it in
three weeks cannot.

## Related skills

- `octoperf-validation-triage` — the first validation run will need it.
- `octoperf-auto-correlation` — for the dynamic values that break on replay.
- `octoperf-scenario-composition` — for load shapes and Set Up / Tear Down.
- `octoperf-sla` — for rebuilding the BlazeMeter failure criteria.
