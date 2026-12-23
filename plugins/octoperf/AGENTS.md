# OctoPerf MCP — Agent guide

This file tells any CLI agent (Codex CLI, Aider, Cursor, Continue.dev,
Claude Code, …) how to drive the **OctoPerf MCP server** in this project.
Drop it at your project root and your agent will pick it up automatically.

OctoPerf is a load-testing platform. The MCP server exposes its REST API
as MCP tools so an agent can: import Virtual Users (HAR / JMX / Postman /
Playwright / K6 / WebDriver / URLs), edit them (variables, HTTP
servers, correlation rules), validate them functionally, run load
scenarios, and read back metrics — all without leaving the chat.

## Connect once

The server speaks OAuth 2.1 + PKCE + DCR. There is **no API key**; every
tool call carries a short-lived JWT minted from your user identity.

**Claude Code — quickest path: the official plugin.** It bundles the MCP
server registration, this `AGENTS.md`, and the workflow skills in
one install:

```text
/plugin marketplace add OctoPerf/octoperf-claude-plugins
/plugin install octoperf@octoperf
```

For everything else, register the MCP endpoint manually:

| Client                 | Setup                                                                                                  |
|------------------------|--------------------------------------------------------------------------------------------------------|
| Claude.ai              | Settings → Connectors → Add Custom Connector → `https://api.octoperf.com/mcp`                          |
| Claude Code (manual)   | `claude mcp add octoperf --transport http https://api.octoperf.com/mcp`                                |
| Claude Desktop         | Add the MCP server URL `https://api.octoperf.com/mcp` in `claude_desktop_config.json`                  |
| Cursor / Continue.dev  | Add the MCP server URL `https://api.octoperf.com/mcp` in the MCP config; browser opens for OAuth login |
| MCP Inspector          | `npx @modelcontextprotocol/inspector https://api.octoperf.com/mcp` (Streamable HTTP)                   |

For self-hosted Enterprise, swap the host for your instance (e.g.
`https://octoperf.example.com/mcp`).

Revoke at any time from **Account → Connected applications** on OctoPerf UI.

### Claude.ai web: allow the OctoPerf host for presigned URLs

Tools that move file bytes — `upload_project_file`,
`download_project_file`, `download_bench_result_file`, `export_virtual_user`, the PDF
leg of `export_bench_report_pdf` and `download_bench_report_pdfs`, every `import_*_virtual_user` /
`upload_jmx_virtual_user` that consumes a file (HAR, JMX, Postman,
Playwright), and any Playwright trace / HAR / JTL pull — return a
short-lived **presigned URL** pointing at the OctoPerf REST API (same
origin as the MCP server: `https://api.octoperf.com`, or your
self-hosted host). On Claude.ai web, the OAuth trust granted
when connecting the MCP server does **not** authorize Claude's sandbox
to reach that host: a workspace admin must add `octoperf.com` (or
`*.octoperf.com` to also cover an on-prem deployment) under
**Claude.ai → Organization Settings (Admin only) → Capabilities →
Domain allowlist → Additional allowed domains**. The dropdown can
stay on **None** (no preset list needed); the manual entry alone is
enough. The setting is org-scoped: members inherit it, no per-user
action required.

This limitation only applies to the Claude.ai web (and Desktop)
clients. Claude Code CLI, Cursor, Continue.dev and MCP Inspector
execute the fetch themselves and are not gated by this allowlist.

## Tool catalogue

All tools are also exposed as same-named MCP prompts (slash commands
`/mcp__octoperf__<tool>` in clients that support them).

### Discovery

**Start every session with `get_current_user`**, then open your first reply with
one line naming the platform, the account and whether it administers the
platform — "You are connected to the OctoPerf SaaS (https://api.octoperf.com/ui,
18.1.0) as alice@corp.com (platform administrator)" — before answering what was
asked. Once per session, in the user's language. Several OctoPerf servers
(local, preprod, SaaS) can be registered at once and nothing else distinguishes
them — and the same account is `ADMIN` on one workspace and `VIEWER` on the
next, so this is also how you know what you may do before you attempt it. Its
`platform.deployment`, `SAAS` or `SELF_HOSTED`, says which case applies wherever
this guide or a skill describes both, and a tool that works on the SaaS only is
not listed by a self-hosted server.

| Tool                                  | Purpose                                                |
|---------------------------------------|--------------------------------------------------------|
| `get_current_user`                    | Who this session is connected as: account id, `username` (the e-mail the member tools address it by), `platformAdmin`, every workspace with the role held there, and the `platform` (web UI address, version, `SAAS` or `SELF_HOSTED`) |
| `list_workspaces`                     | Workspaces the user is a member of, each with the `role` the connected account holds on it |
| `list_projects_by_workspace`          | DESIGN projects in a workspace                         |
| `list_scenarios_by_project`           | STANDARD-mode scenarios of a project                   |
| `list_virtual_users`                  | Virtual Users (VUs) of a project                       |
| `list_docker_providers_by_workspace`  | The workspace's own providers (id, type, driver, locations), not the public ones |
| `list_public_docker_providers`        | Public providers every workspace can run on            |

### Workspace & project

A workspace scopes **members, load-generator providers and their agents, and
notifications**; a project scopes **virtual users, scenarios, monitors and
reports**. **Read `octoperf://skills/workspace`** before adding someone to a
workspace or changing what they can do.

| Tool                  | Purpose                                                |
|-----------------------|--------------------------------------------------------|
| `create_workspace`    | New workspace — its own members and load-generator providers. **Not deletable from here, and not self-service**: removal goes through the platform administrator (on-premise) or an OctoPerf support request (SaaS). Create one only for a separate set of members or load generators; to merely group work, `create_project` in an existing workspace |
| `update_workspace`    | Rename / re-describe a workspace (Admin role required) — the name is what every member sees in the switcher; membership, projects, providers and notifications untouched |
| `list_workspace_members` | Who has access to a workspace and with which role — members are named by the e-mail their account is registered under |
| `get_current_user`    | Which account the session is authenticated as, its role on each workspace — the way to know whether a member change is about to hit yourself — and the platform it is connected to |
| `add_workspace_member` | Give an **existing** OctoPerf account access — **not an invitation**, an unknown address is refused and nothing is e-mailed; arrives as VIEWER unless a role is passed |
| `set_workspace_member_role` | **Destructive** — replace a member's access with ADMIN / TESTER / TEST_EXECUTOR / VIEWER; a workspace keeps at least one admin, and a user stays admin of at least one workspace |
| `remove_workspace_member` | **Destructive** — take a member's access away (account and other workspaces untouched); the last admin cannot be removed |
| `create_project`      | New DESIGN project in a workspace                      |
| `update_project`      | Rename / re-describe / re-tag an existing project      |
| `delete_project`      | **Destructive** — the widest delete here: the project goes, and with it every Virtual User, scenario, variable, correlation rule, HTTP server, file, monitor, SLA profile, scheduled job, and every past bench result and report of that project. No restore. Guarded: the project's exact current name must be passed as `confirmProjectName`, so read it from `list_projects_by_workspace` and have the user confirm that name — two projects of one workspace often look alike |

Names are **80 characters** at most and descriptions **2000** — the bounds the web
forms enforce. Past them the entity's own edit form is invalid the moment it opens,
so the write is refused rather than truncated.

### On-premise providers & agents

Run load generators on **your own machines**. A provider *supplies* load
generators **through agents** you install — each agent starts load generators on
demand; the provider itself runs none. It is a localized load **capacity** (VUs
per location); an agent is one Docker container per machine — **one agent per
machine** (a single agent runs many load generators; stacking agents does not
add capacity). On-premise is chosen mostly for **reach**: agent machines must be
able to hit the app under test (internal/private targets the Cloud can't) and
must **not** be the machine hosting that app. Read
`octoperf://skills/onpremise-agent` before using these.

| Tool                                     | Purpose                                                                                          |
|------------------------------------------|--------------------------------------------------------------------------------------------------|
| `create_onpremise_docker_provider`       | New PRIVATE on-premise provider with one or more named locations (name + lat/long)               |
| `add_provider_location`                  | Add a location to an existing provider                                                           |
| `update_provider_location`               | Rename / move a location — **renaming orphans its agents** (returns `orphanedAgents`)            |
| `remove_provider_location`               | **Destructive** — drop a location; its agents are orphaned                                       |
| `get_onpremise_docker_agent_command`     | The `docker run` command to install an agent on a machine for a provider location                |
| `get_onpremise_kubernetes_agent_command` | The `helm install` commands to install a Kubernetes agent (one per node) for a provider location |
| `list_provider_agents`                   | Agents of a provider (state, host) + per-agent uninstall command (Docker or Helm)                |
| `sanity_check_provider`                  | Agents sharing a machine, memory per agent declared too low, a name shared with a provider       |

### Static IPs & dedicated IPs

A cloud provider (AWS, DigitalOcean, Azure) can hold static IPs its load
generators send their traffic from. Dedicated-IP providers are the ones the
OctoPerf SaaS manages for customers who need fixed source IPs: listing them is
for OctoPerf administrators only, and a self-hosted server does not list
`list_dedicated_ip_providers`: a self-hosted OctoPerf has none.

| Tool                              | Purpose                                                                                     |
|-----------------------------------|---------------------------------------------------------------------------------------------|
| `list_dedicated_ip_providers`     | OctoPerf SaaS administrators: the dedicated-IP providers (id, driver, locations)            |
| `list_static_ips_by_provider`     | Static IPs of a provider: address, region, zone, attached instance                          |
| `release_static_ips`              | **Destructive** — release IPs at the cloud, one after the other; returns released and failed |

### Administration — maintenance tasks & reports

The background maintenance tasks of the platform, the orphan cleanups among them, run only when an
OctoPerf platform administrator launches them: anyone else is refused (403).
`list_maintenance_tasks` names the tasks a node runs, each with its `description`, what a run of it
does, its `defaults`, the settings a launch starts from, whose `@type` says the kind of run, and the
run in progress of each. `run_maintenance_task` launches any of them with its `defaults`, the live
load waste review among them. `run_cleanup_task` launches a task whose defaults are
`CleanupSettings`, in the background, with a `mode` (DRY_RUN counts what it would delete and deletes
nothing, DELETE deletes), a `maxPercent` (the share of the examined entities a run may delete, from
0 to 100) and an optional `maxPerSecond` (the pace, at least 0.5; omitted for an unpaced run): start
from the defaults, and DRY_RUN first. A run over its `maxPercent` deletes nothing and reports
OVER_LIMIT: review its report, then launch it again with a higher `maxPercent`.
`stop_maintenance_task` asks a running one to stop at its next deletion. Each run of a maintenance
task leaves a report: a status (COMPLETED; OVER_LIMIT when a sweep found more than its `maxPercent`
and stopped before deleting; STOPPED when an administrator stopped it; or FAILED), a mode (APPLY
when it changed what it found, as a cleanup launched with DELETE does, or DRY_RUN when it only
counted what it would change), a one-line summary, and markdown details (for a cleanup, one line
per sweep: what it deleted or repaired, what it spared, why it stopped).
`list_maintenance_reports` reads those reports to audit a run.

| Tool                              | Purpose                                                                                               |
|-----------------------------------|-------------------------------------------------------------------------------------------------------|
| `list_maintenance_tasks`          | Administrators: maintenance tasks a node runs, with their description, `defaults` and run in progress |
| `stop_maintenance_task`           | Administrators: ask a running task to stop at its next deletion; 404 unknown, 409 idle                |
| `run_cleanup_task`                | **Destructive** — launch a cleanup: DRY_RUN deletes nothing, DELETE deletes; 409 if it runs           |
| `run_maintenance_task`            | **Destructive** — launch any task with its `defaults`; 404 unknown, 409 if it runs                    |
| `list_maintenance_reports`        | Administrators: the latest maintenance reports, newest first, of a task or of every task              |

### Administration — runtime settings

`list_settings` reads the settings an administrator changes at runtime, for the whole cluster, and
`update_setting` changes one, at once on every node.

| Tool                              | Purpose                                                                                     |
|-----------------------------------|---------------------------------------------------------------------------------------------|
| `list_settings`                   | Administrators: the settings changed at runtime, with their current and default values       |
| `update_setting`                  | **Destructive** — change one cluster-wide at once; 404 unknown key, 400 refused value        |

### Virtual User — read & inspect

| Tool                                       | Purpose                                                                 |
|--------------------------------------------|-------------------------------------------------------------------------|
| `get_virtual_user`                         | Full action tree (heavy — polymorphic children, headers, postData, …); for a run's step order, read `get_report_tree_values` rows instead |
| `describe_virtual_user`                    | Compact `VirtualUserListing` (id, name, tags, timestamps, `url` deep-link) — chain after a presigned import to surface the UI link |
| `sanity_check_virtual_user`                | Static design checks — non-destructive, no credit cost                  |
| `get_virtual_user_validation_index`        | Runs per action, in tree order, each named as the UI names it           |
| `get_validation_failure_detail`            | The four HTTP entities of one failing action (sent/recv request/response) |
| `fetch_validation_http_body`               | Pull a single HTTP body recorded during validation                      |
| `get_virtual_user_validation`              | Latest validation run state on a VU                                     |

### Virtual User — import

Imports split in two shapes:

- **File-backed imports** (`import_har_virtual_user`,
  `import_postman_virtual_user`, `import_playwright_virtual_user`,
  `import_k6_virtual_user`, `upload_jmx_virtual_user`) mint a short-lived
  presigned upload URL.
  The client POSTs the file directly to the OctoPerf REST host (bypassing
  the MCP server for the bytes); the REST response is a raw
  `VirtualUser` (HAR / Postman / Playwright / K6) or an array of Virtual
  Users (JMX), neither of which carries a `url` deep-link. **Always
  chain into `describe_virtual_user`** with each returned `id` to obtain
  the compact listing and the link to the Virtual User page.
- **In-process imports** (`import_urls_virtual_user`,
  `import_webdriver_virtual_user`) accept their input as a tool
  parameter (URL list) and both answer directly with
  `{virtualUser, requests}` — no follow-up call needed: the listing
  under `virtualUser` (its `id`, `url`…) and `requests`, how many HTTP
  requests (URL list, crawled links included) or navigation steps
  (WebDriver) the import created.
  `convert_playwright_trace_to_virtual_user` answers the same way, from the
  traces of a validation run (a bench result) instead of a parameter.

Every import names a new Virtual User after its source — the host of
the first URL, the spec or script file, the collection, the project's
own names — and numbers it (`shop (2)`) when the project already holds
that name: two Virtual Users sharing a name merge their samples in test
results. `import_urls_virtual_user`, `import_webdriver_virtual_user` and
`import_playwright_virtual_user` also take an optional `name`, kept as
given; there is no need to rename a Virtual User after importing it.

| Tool                              | Shape    | Source                                                                                   |
|-----------------------------------|----------|------------------------------------------------------------------------------------------|
| `import_har_virtual_user`         | upload   | HAR capture; a `containerTimeline` part names the containers                             |
| `import_postman_virtual_user`     | upload   | Postman v2.1 JSON                                                                        |
| `import_playwright_virtual_user`  | upload   | Single `.spec.ts` file, named after it; add helpers / `package.json` afterwards via `patch_virtual_user` |
| `convert_playwright_trace_to_virtual_user` | direct | Playwright traces of a validation run (`validate_virtual_user`), one container per top-level `test.step()`; answers `{virtualUser, requests}` |
| `import_k6_virtual_user`          | upload   | One `files` part per `.js` / `.ts` source, named as the scripts import them. Read `octoperf://skills/k6-scripting` **before writing the scripts** — the project's variables reach them through `__ENV` and a generated `./octoperf.js`, and `octoperf.js` / `__octoperf_*` are reserved names |
| `upload_jmx_virtual_user`         | upload   | JMeter `.jmx` (creates one or more VUs)                                                  |
| `analyze_neoload_project`         | upload   | NeoLoad archive → portability assessment, writes nothing. Run it **before** importing    |
| `import_neoload_virtual_user`     | upload   | NeoLoad project folder or its `config.zip` (VUs + servers + variables + scenarios)       |
| `analyze_loadrunner_project`      | upload   | Zipped VuGen script folder → portability assessment, writes nothing. Ship `data/` with it |
| `import_loadrunner_virtual_user`  | upload   | Zipped VuGen script folder + its `.lrs` (VUs + servers + variables + `.dat` + scenarios)  |
| `analyze_gatling_project`         | upload   | Zipped Gatling project (Java, Scala or Kotlin simulations) → what converts to a K6 Virtual User, writes nothing |
| `analyze_katalon_project`         | upload   | Zipped Katalon Studio project (the folder holding its `.prj`) → inventory, route of each test case, what needs a human, the execution `profiles` it holds, writes nothing |
| `import_katalon_virtual_user`     | upload   | Zipped Katalon Studio project → HTTP VUs (Web Service) and Playwright VUs (Web UI) + servers + variables + data files; `providerId` adds one scenario; `profile` converts with one of the `profiles` instead of the default |
| BlazeMeter tests                  | agent    | No import tool — you call the BlazeMeter API yourself, then reuse `upload_jmx_virtual_user` / `upload_project_file`. Read `octoperf://skills/blazemeter-migration` |
| `import_urls_virtual_user`        | in-proc  | URL list → HTTP VU; `CRAWL` (default) adds each page's same-host `<a href>` links, one level, 20 per URL — never images, CSS or scripts; CRAWL fetches no link from loopback, link-local or cloud metadata targets |
| `import_webdriver_virtual_user`   | in-proc  | URL list → browser VU                                                                    |
| `create_sample_virtual_user`      | in-proc  | OctoPet sample VU of one engine (`JMETER`, `K6`, `PLAYWRIGHT`): a buyer journey on pet.octoperf.com, with its variables and SLA profile; a new VU, runs nothing |
| `update_virtual_user`             | —        | Edit metadata (name/description/tags); tree untouched                                    |
| `backup_virtual_user`             | —        | Duplicate a VU + tag it `backup` before a risky change (no VU versioning in OctoPerf)    |
| `export_virtual_user`             | download | The VU in its original format, as a ZIP that runs locally as is — the quickest way to reproduce or debug outside OctoPerf: the generated `.jmx` + every project file in `resources/`, as on a load generator (`jmeter -n -t`, one iteration of one user, secrets as `-JNAME=value`), the Playwright files (`npx playwright test`), or a K6 folder (`k6 run`, local `octoperf.js` + the CSV files). Secrets are never exported |
| `patch_virtual_user`              | —        | Edit the action tree via RFC 6902 JSON Patch                                             |
| `delete_virtual_user`             | —        | **Destructive** — drops the tree                                                         |

**Read `octoperf://skills/har-recording` before recording browser traffic or
importing a HAR** — without a `containerTimeline` the whole capture lands in a
single container.

**Read `octoperf://skills/k6-scripting` before writing, importing or editing a
K6 script.** A K6 Virtual User is nothing but its files (no npm install, no
bundler), and the platform adds two things to them at run time: `__ENV.<name>`
for every **constant** and **secret** of the project, and a generated
`./octoperf.js` exporting `run`, `vars`, `random(name)`, `csv(name)` and
`row(name)`. List variables are not exposed to K6 scripts; use a CSV variable
for tabular data. `octoperf.js` and the prefix `__octoperf_` are **reserved file
names** — the sanity check rejects a user script taking either. CSV files are
split per container, so `csv()` / `row()` only ever see this injector's rows,
and a CSV variable counts as used only when the script **quotes its name
literally** (`row('customers')`) — a computed name leaves the file undownloaded.

**Read `octoperf://skills/neoload-migration` before importing a NeoLoad
project, and `octoperf://skills/loadrunner-migration` before importing a
LoadRunner script.** The shape of what those two answer with is
`octoperf://schema/neoload-assessment` and
`octoperf://schema/loadrunner-assessment` — the upload bypasses the MCP server
for both the bytes and the response, so neither appears in a tool's
`outputSchema` and the schema resource is where the vocabulary lives. The import is best-effort by design: it converts what has an
OctoPerf equivalent and hands back everything else in `unconverted`,
each entry carrying a `kind`, the `marker` planted in the tree where there
is one, and — for most kinds — a `facts` object holding the values to act
on. No entry carries prose: the sentence saying what happened, and what to
do about it, is the skill's entry for that `kind`, in the reference its
table names. What to *do* about each kind — which of the three container modes rebuild, why a
streamed request cannot, where an SLA profile has to be attached, which
counters to select on a recreated monitor — lives in the skill and
nowhere else. Without it you have the findings and not the playbook.

**Read `octoperf://skills/gatling-migration` before converting a Gatling
project.** There is no Gatling import: each simulation is rewritten as a K6
Virtual User (`import_k6_virtual_user`), its injection profile rebuilt as a
closed load (`create_scenario_from_k6_options`), and validated.
`analyze_gatling_project` answers with `octoperf://schema/gatling-assessment`:
the portability verdict, one summary per simulation with its injection steps,
and every construct with no K6 counterpart by source and line.

`analyze_katalon_project` reads a Katalon Studio project without converting it
and answers with `octoperf://schema/katalon-assessment`: a provisional
portability verdict, the inventory, the route of each test case (Web Service,
Web UI, mixed, mobile, Windows or none), the execution profiles the project
holds (`profiles`), and what needs a human, kind by kind. Run it first. Pass
`profile` with one of those names to either tool to use that profile's
GlobalVariable values instead of the default; an unknown name is refused, with
the profiles the project has. `import_katalon_virtual_user` then converts the
project: Web
Service test cases become HTTP Virtual Users, Web UI test cases Playwright
Virtual Users, with their servers, variables and data files. What has no
OctoPerf equivalent comes back in `assessment.unconverted`, its kinds described
by the same schema; a Playwright spec keeps each such line as a
`// [UNCONVERTED] <KIND>: <source>` comment. With a `providerId`, it also
creates one scenario named after the Katalon project. **Read
`octoperf://skills/katalon-migration` before importing**: which test cases are
worth a load test, and what to do about each kind of entry.

#### When the upload is too big

Presigned uploads stream the bytes directly to the OctoPerf REST host
in a single `multipart/form-data` POST — they are bounded only by the
backend's own request-size limit, not by the MCP tool-call token budget.
If a client environment still can't perform the POST (no network access,
sandbox restrictions, file too big for the backend, …), don't fail the
task: tell the user to upload the file manually through the OctoPerf
web UI. Discover the project URL via `list_projects_by_workspace` and
point them at it — the UI's import / files pages do the same upload
server-side.

### Variables (parameterization)

| Tool                       | Purpose                                            |
|----------------------------|----------------------------------------------------|
| `list_variables`           | List all variables (with usage)                    |
| `create_constant_variable` | Same value on every read                           |
| `create_csv_variable`      | Row-by-row from an uploaded CSV                    |
| `create_counter_variable`  | Auto-incremented integer                           |
| `create_random_variable`   | Random value within constraints                    |
| `create_secret_variable`   | Plaintext stored encrypted, redacted in UI/logs    |
| `delete_variable`          | **Destructive**                                    |

**How a variable reaches the script depends on the engine.** A JMeter VU reads
`${variableName}` in any action field. A Playwright VU reads constants and
secrets as `process.env.<name>`. A **K6** VU reads the same two kinds as
`__ENV.<name>`, and everything else — randoms, CSV rows, the run's own identity
— through the generated `./octoperf.js` module
(`octoperf://skills/k6-scripting`). Counter variables have no K6 equivalent:
use `__VU` / `__ITER` / `k6/execution`, and list variables are not exposed to K6
scripts at all: use a CSV variable for tabular data.

### HTTP servers

| Tool                          | Purpose                                                 |
|-------------------------------|---------------------------------------------------------|
| `list_http_servers_by_project`| baseUrl + timeouts + IP-spoofing flag                   |
| `list_http_server_usages`     | Which VUs reference a given server                      |
| `get_http_server`             | One server: baseUrl + timeouts + IP-spoofing flag       |
| `update_http_server`          | **Destructive** — protocol / hostname / port / timeouts |
| `delete_http_server`          | **Destructive**                                         |
| `delete_unused_http_servers`  | **Destructive** — bulk cleanup                          |

### Project files (CSV, fixtures…)

| Tool                       | Purpose                                                |
|----------------------------|--------------------------------------------------------|
| `list_project_files`       | Files attached to a project                            |
| `read_project_file_lines`  | Slice of a file by line range                          |
| `upload_project_file`      | Add / overwrite a file (e.g. CSV used by a variable)   |
| `download_project_file`    | Presigned GET URL (single-use, ~5 min) to pull a file  |
| `delete_project_file`      | **Destructive**                                        |

### Correlation (dynamic-value extraction)

| Tool                                   | Purpose                                                                |
|----------------------------------------|------------------------------------------------------------------------|
| `list_correlation_frameworks`          | Built-in presets (SAML, OAuth, .NET, Java, Token, AzureAD, …)          |
| `add_correlation_framework_to_project` | Add a preset's missing rules to the project (`rules` created, `alreadyPresent` skipped); no VU changes until applied |
| `list_correlation_rules`               | Project-defined regex rules                                            |
| `create_correlation_rule`              | New regex rule                                                         |
| `delete_correlation_rule`              | **Destructive**                                                        |
| `apply_correlations_to_virtual_user`   | Async re-walk the VU and rewrite extractors/usages, every rule or only `correlationRuleIds` — returns a task id, which may end `PARTIAL` (a rule did not run) |

### Design SLA profiles

Pass/fail bands on a Virtual User's own metrics (response time, errors, Apdex, …), and on its custom metrics (K6 Trends, Playwright Core Web Vitals, Server-Timing entries) by name. A profile is inert until it is attached to a VU; on every run the attached profiles become an SLA monitor connection whose breaches surface through `get_report_threshold_alarms`. Attached, they are one of the three lines the scenario page shows under **Pass Criteria**. **Unrelated to `create_sla_monitor`**, which is a project-scoped monitor with a fixed counter set. **Read `octoperf://skills/sla` before creating or editing one.** Create-then-patch: `create_sla_profile` pre-fills the same sourced defaults as the web UI, then retune with `patch_sla_profile`.

| Tool                                    | Purpose                                                                                          |
|-----------------------------------------|--------------------------------------------------------------------------------------------------|
| `list_sla_profiles`                     | Profiles of a project — metrics constrained, threshold count, UI deep-link (bands omitted)        |
| `get_sla_profile`                       | Full profile: every metric group and its graded bands                                            |
| `list_sla_threshold_defaults`           | Suggested bands per metric or custom metric name (Core Web Vitals), without creating anything — pass `metrics` / `customMetrics`, the full table is large |
| `create_sla_profile`                    | New profile pre-filled with the default bands of the named metrics and custom metrics             |
| `patch_sla_profile`                     | **Destructive** — RFC 6902 patch: retune a band, add/remove a metric group                        |
| `delete_sla_profile`                    | **Destructive** — detach it everywhere first                                                      |
| `attach_sla_profile_to_virtual_user`    | Bind the profile to a VU (idempotent) — nothing fires before this                                  |
| `detach_sla_profile_from_virtual_user`  | **Destructive** — unbind; the profile stays available to other VUs                                 |

### Design — snippets

Reusable code the editors offer: a JSR223 script (`GROOVY`, `JAVA`, `JAVASCRIPT`), an If or While condition (`GROOVY_CONDITION`, `JAVASCRIPT_CONDITION`), a K6 script (`K6`) or a Playwright script (`PLAYWRIGHT`). **Built-in** snippets ship with OctoPerf and are read-only. **Workspace** snippets are shared by every project of the workspace, and a script takes one by copy: a later edit does not reach a script that already took it. The code is in Ace snippet format: a tab stop `${1:default}` marks a value to fill in: replace it with its value before writing the code into a virtual user, and `\$` is a literal `$`, and `\\` a literal `\`: halve doubled backslashes when writing the code into a virtual user, double them in code you create.

| Tool                                    | Purpose |
|-----------------------------------------|---------|
| `list_snippets`                         | Snippets a project can use in its editors: id, source (`BUILT_IN` or `WORKSPACE`), name, language, `tabTrigger`, no code. Built-in first, then the workspace's; `language` keeps one editor's. |
| `get_snippet`                           | One snippet in full, with its code in Ace format. The list gives no code: read it here before showing or inserting one. |
| `create_snippet`                        | New workspace snippet, shared by every project of the workspace: name, editor, optional `tabTrigger` and description, code of 65 536 characters at most. A script takes it by copy. |
| `update_snippet`                        | **Destructive** — partial change of a workspace snippet: a `null` field keeps its value, an empty `tabTrigger` or `description` removes it. A built-in snippet answers not found; a script that took a copy keeps its code. |
| `delete_snippet`                        | **Destructive** — deletes a workspace snippet for every project of its workspace, for good. A script that took a copy keeps its code. A built-in snippet answers forbidden. |

### Runtime — scenarios

A scenario says what runs and under which load. What says the run **passed** is not on
it: the scenario page shows that as **Pass Criteria**, computed from the SLA profiles the
Virtual Users it plays carry and from the project's enabled monitors. Worth naming once
while composing a test — never worth forcing. `octoperf://skills/scenario-composition`
covers the step and how to read the criteria a test already has.

| Tool                             | Purpose                                                                                                                                         |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `create_scenario_ramp_up`        | Scenario with ramp-up + hold load (VUs + provider + one-or-more regions round-robin); the scenario is saved and `blockingErrors` (the sanity check's ERRORs) comes back in the result. Like the next two, takes an optional live load margin (the scenario's `liveLoad`), set by `extraVusPercent` and `extraDurationSec` (the latter at most 25 % of the planned duration where the installation sets a live load range: OctoPerf's SaaS), that `set_live_load_target`, `scale_live_load` and `extend_live_load` may use while the test runs |
| `create_scenario_ramp_up_down`   | Scenario with ramp-up + plateau + ramp-down (for soak tests with controlled wind-down); the scenario is saved and `blockingErrors` (the sanity check's ERRORs) comes back in the result                                                        |
| `create_scenario_stairs`         | Scenario with ascending stairs (N discrete steps to target users — for capacity-finding tests); the scenario is saved and `blockingErrors` (the sanity check's ERRORs) comes back in the result |
| `create_scenario_from_k6_options` | Scenario reproducing the load a K6 script declares, one profile per K6 scenario, from `k6 inspect --execution-requirements` run locally; lists what did not convert (`octoperf://skills/k6-scripting`); the scenario is saved and `blockingErrors` (the sanity check's ERRORs) comes back in the result |
| `get_scenario`                   | Full Scenario (metadata + userProfiles with load shapes + engine settings)                                                                      |
| `update_scenario`                | Edit metadata (name/description/tags); userProfiles untouched                                                                                   |
| `patch_scenario`                 | Edit the full scenario via RFC 6902 JSON Patch                                                                                                  |
| `update_user_profile` | **Destructive** — re-point one user profile: its Virtual User, provider or location. Swapping to a VU of another type swaps the engine block and resets that profile's engine settings; the profile is saved and `blockingErrors` (the sanity check's ERRORs on it) comes back in the result |
| `delete_scenario`                | **Destructive** — drops the scenario configuration                                                                                              |
| `schedule_scenario_once`         | **Destructive (credits on fire)** — schedule a one-shot scenario run at a given ISO-8601 datetime                                               |
| `schedule_scenario_cron`         | **Destructive (credits on each fire)** — schedule recurring runs from a Unix 5-field cron expression evaluated in UTC (NOT Quartz / no seconds) |
| `list_scheduled_jobs_by_project` | List all scheduled jobs of a project — id, scenarioIds (in run order), name, trigger description, enabled flag, nextRun                         |
| `enable_scheduled_job`           | Re-arm a paused job (**re-arms a destructive action**)                                                                                          |
| `disable_scheduled_job`          | Pause a job without deleting — re-enable later via `enable_scheduled_job`                                                                       |
| `delete_scheduled_job`           | **Destructive** — drop the schedule entry (past runs stay in history). Prefer `disable_scheduled_job` for a reversible pause                    |

**Load-shape vocabulary** — when the user describes a load using OctoPerf's UI terms, map to:

| UI term                     | Shape                             | Tool                                            |
|-----------------------------|-----------------------------------|-------------------------------------------------|
| **Smooth**                  | ramp-up → plateau → ramp-down     | `create_scenario_ramp_up_down`                  |
| **Sustained**               | ramp-up → plateau (no ramp-down)  | `create_scenario_ramp_up`                       |
| **Stress**                  | N discrete steps up to peak       | `create_scenario_stairs`                        |
| **Custom** (point-by-point) | arbitrary inflection points       | `patch_scenario` against `userProfiles[i].load` |

WebDriver-based virtual users are **capped at 1 concurrent user per UserProfile** in the engine (real-browser CPU contention). Don't propose a ramp to N users on a WEB_DRIVER VU — split across N UserProfiles instead.
Prefer Playwright-based virtual users over WebDriver-based virtual users.

### Runtime — validate & run

| Tool                          | Purpose                                                                                                                                                                                                                                                                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `validate_virtual_user`       | Starts a functional check (1 user, N iterations). Returns `(benchResultId, state)`. No credit cost. `providerId`, `location`, `iterations` and the engine default to the settings of the Virtual User's last validation run, or to the defaults of its type; until a run has saved them, pass `providerId` and `location`. The settings a run uses become the Virtual User's validation defaults. `entrypointFileName` picks the script a K6 validation starts with. |
| `sanity_check_scenario`       | **PRE-FLIGHT** — sanity check of the scenario: every issue, from ERROR to INFO, with the user profile to fix (`update_user_profile` takes its id). No credit cost. An ERROR makes `run_scenario` and every scheduled fire refuse the scenario.                                                                                                          |
| `get_scenario_matching_plans` | **PRE-FLIGHT** — list the account's subscriptions / plans that can host the scenario, with per-plan caps (concurrency, real-browser, duration) and the actual VU count each plan would allocate. Call before `run_scenario` to avoid burning credits on an under-sized plan.                                                                          |
| `list_active_subscriptions`   | Account-level inspection: every usable subscription on the account (status `active` / `trialing` / `cancel_at_period_end`) with full plan caps (maxConcurrentUsers, maxRealBrowserUsers, maxProfilesPerScenario, maxTestDurationSec, remainingTests). Use when `get_scenario_matching_plans` returned empty to explain which cap blocks the scenario. |
| `run_scenario`                | **Destructive (credits)** — starts a real load test. Returns the bench result id. A scenario with no live load margin cannot be raised above its planned peak nor extended once running: check with the user first.                                                                                                                                   |
| `get_bench_status`            | Progress, a percentage between 0 and 100, for a running test, live extensions included                                                                                                                                                                                                                                                                |

### Runtime — bench results

| Tool                                  | Purpose                                                                                                                                                                                               |
|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `get_bench_result`                    | Full bench result entity (canonical state lookup — CREATED/PENDING/…/RUNNING/FINISHED/ABORTED/ERROR); `scenarioId` is the copy frozen in `resultProjectId` at launch, the scenario run is the one of the same name in `designProjectId` |
| `list_bench_results_by_project`       | One row per run of a project, filtered by a start window (`fromMs`, `toMs`): state, start, end, duration, the planned and the measured peak of virtual users, the ids of the reports citing the run                                     |
| `stop_bench_result`                   | **Destructive** — aborts a running bench (terminal state = ABORTED)                                                                                                                                   |
| `get_live_load_state`                 | Live state of a RUNNING STANDARD test: per user profile run by duration, its users now (`expectedVus`, and `measuredVus` as its load generators last reported, null when none did lately, capped at the target for K6), its target (`targetVus`, reached at `transitionEndMs`), its range (`minVus`, its floor, and `maxVus`, its cap from the live load margin), `maxEndMs`, its end (`endMs`, live extensions included) and whether it `ended`; its times (`elapsedMs`, `endMs`, `maxEndMs`, `transitionEndMs`) count from its own first request of the main phase (0 while its setUp runs, its load generators boot or before that request); read it before a live change |
| `set_live_load_target`                | **Destructive** — change the users of one user profile of a RUNNING STANDARD test, ramping over `transitionSec`; brought into the profile's live load range: capped at its peak plus the live load margin (`extraVusPercent`), or at its peak alone, and raised to its floor (`minVus`) when below; not iterations nor a profile already ended |
| `hold_live_load`                      | **Destructive** — hold one user profile of a RUNNING STANDARD test at the users it runs now, at once: a ramp in progress stops there until a new target; not iterations nor a profile already ended, nor one below its floor (`minVus`) |
| `extend_live_load`                    | **Destructive** — make a RUNNING STANDARD test last `durationSec` longer, for each user profile run by duration, capped at the extra time of the live load margin (`extraDurationMs`, at most 25 % of the planned duration where the installation sets a live load range: OctoPerf's SaaS); skips a profile already ended; refused when none can be extended |
| `scale_live_load`                     | **Destructive** — scale all user profiles (every user profile run by duration) of a RUNNING STANDARD test: multiply their users by `percent` / 100, each from the users it is heading to, brought into its live load range (capped at its live load margin, raised to its floor), ramping over `transitionSec`; a `PartiallyAppliedException` is retried with the same values |
| `list_live_load_commands`             | History of the live load commands of a bench result, oldest first: each target (`kind` TARGET, HOLD or SCALE; `askedVus` above `vus` when the margin capped it, below when the floor raised it) and extension (`askedDurationMs` above `durationMs` when capped), with `endMs` (ms since that profile's first request of the main phase, its clock may read up to 5 s ahead), who sent it (`userId`, `username`) and when (`created`, epoch ms) |
| `list_bench_docker_logs`              | Docker container logs of the bench launch (same panel the web UI streams) — diagnose ERROR / stuck PREPARING / INITIALIZING runs                                                                      |
| `list_bench_result_files`             | JMeter logs + JTL / HAR / screenshots / attachments stored against a benchResultId (also covers validation runs)                                                                                      |
| `read_bench_result_file_lines`        | Read a contiguous range of lines from one of those files (gzip-transparent; binary files return garbage)                                                                                              |
| `download_bench_result_file`          | Mint a presigned GET URL (single-use, ~5 min) to pull one bench-result file directly — Playwright `trace.zip`, screenshots (`.png`), HAR archives, any binary artefact the line reader can't surface. |

**Bench-result state machine** — drives when log files / report metrics become available:

```
CREATED → PENDING → SCALING → PREPARING → INITIALIZING ─┬─→ ERROR     (terminal — provisioning failed)
                                                         └─→ RUNNING → ┬─→ FINISHED (planned end)
                                                                       └─→ ABORTED (external stop)
```

- Log files (`list_bench_result_files`) and the default report's metrics are populated only once the state is terminal (FINISHED / ABORTED / ERROR). Polling earlier returns an empty set.
- Validation logs are erased **after 7 days** or when the user leaves the design screen — don't promise to read old validation logs.
- `get_bench_status` returns progress as a percentage between 0 and 100 while RUNNING, live extensions included; `get_bench_result` returns the canonical state at any time.
- Docker launch logs (`list_bench_docker_logs`) are the right read when the run is **stuck in PREPARING / INITIALIZING** or ended in **state=ERROR** before JMeter ever started — they show provider quota errors, image pull failures, missing project files, agent boot crashes. Available from the moment the bench is scheduled; no terminal-state wait.

### Runtime — monitoring

Monitors watch an external target (OS / DB / web-server / JMX / Prometheus / New Relic / SLA) during a run, through an **UP agent that can reach it**. Monitors are project-scoped, agents workspace-scoped. **Read `octoperf://skills/monitoring` before creating or configuring one.** Create-then-configure: a `create_*` tool makes the monitor with sensible default counters; refine with the selection tools (mandatory for e.g. a Tomcat webapp). Create / check / discovery contact the agent, so they take a few seconds.

| Tool | Purpose |
|------|---------|
| `list_monitors_by_project` / `get_monitor` | List / inspect monitors (secret-free: type, agent, target, enabled, tags) |
| `list_workspace_agents` | Workspace agents with `state` — pick an `UP` one that reaches the target (project↔workspace gap: pass the project's workspace) |
| `create_linux_monitor` | Linux host over SSH (password or private key) |
| `create_postgres_monitor` / `create_mysql_monitor` / `create_oracle_monitor` | Database over JDBC (url + credentials). **Not SQL Server** — see the JMX row |
| `create_mongodb_monitor` | MongoDB (host / port / database, optional credentials) |
| `create_nginx_monitor` / `create_apache_httpd_monitor` / `create_lighttpd_monitor` / `create_prometheus_monitor` | Web-server status page / Prometheus `/metrics` url (optional credentials) |
| `create_generic_jmx_monitor` / `create_tomcat_monitor` / `create_jmeter_monitor` / `create_iis_monitor` / `create_windows_monitor` / `create_sqlserver_monitor` | JMX endpoint (service url, or host + JMX-RMI port). IIS / Windows / **SQL Server** read Windows perf counters through the OctoPerf Windows/JMX bridge on the target (typically port 1099) — SQL Server is *not* JDBC |
| `create_newrelic_monitor` | New Relic APM (REST API url + api key) |
| `create_sla_monitor` | Self-contained monitor of the test's own per-request SLA metrics (independent of Design SLA profiles) |
| `check_monitor_connection` | Synchronous (waits for the agent, up to ~60s) — asks the agent to open the connection; returns `{reachable, message}` (reachable=true ⇒ reached + creds OK, else message, the agent's short sentence on why it failed) |
| `list_monitor_applications` | Applications the monitor can collect for (Tomcat webapps, Linux/Windows/IIS disks / NICs / processes, SQL Server databases / locks / caches); empty for JDBC DB / HTTP / Prometheus / generic JMX / SLA |
| `preview_monitor_counters` | Counter tree flattened to slash-joined paths + `selectedByDefault` (type default) + `selected` (this monitor's current selection — read back / incremental edit); narrow with `"*"` patterns, capped at 200 paths then `groups` summarizes the families (pass application names to include their counters) |
| `update_monitor_counters` | **Destructive** — replace collected counters by path or `"*"` pattern (a folder keeps its whole subtree, a pattern keeps a whole family); a counter that stays selected keeps its thresholds, folder, renamed name and edited description; fails rather than emptying the monitor when nothing matches; omit paths to reset to defaults |
| `organize_monitor_counters` | File the collected counters into named folders — `groups=["<folder> => <path or pattern>", …]`, first match wins, moved counters keep their thresholds; rearranges only, never re-selects and never contacts the agent |
| `set_monitor_thresholds` | Hang alert thresholds on collected counters — JSON array of `{counters, name (≤ 100 chars), severity, one of above/below/between, occurrences\|seconds}`; the range is the state to warn about, same-named thresholds are replaced; never re-selects, never reshapes, never contacts the agent |
| `get_monitor_counters` | Read side of the three above — what the monitor **actually collects**, each counter under its curated path with name, description, unit and thresholds (in the shape `set_monitor_thresholds` takes, so re-sendable to tune one); narrow with `"*"` patterns, capped at 200; never contacts the agent, and empty ⇒ silent no-op |
| `update_monitor` | **Destructive** — rename / enable-disable / retag / re-point to another agent (does not touch counters) |
| `delete_monitor` | **Destructive** — remove the monitor (past runs' recorded values unaffected) |

### Runtime — APM integrations

An APM integration makes the load generators of a project send APM headers with the requests of
its runs. It belongs to the project and applies to every scenario of it; a project holds at most
one integration of each kind. **Read `octoperf://skills/monitoring`** for which engines
send the headers and what the Check Runtime warning on them means.

| Tool | Purpose |
|------|---------|
| `list_apm_integrations` | The project's APM integrations, each with its kind (`@type`) and, for W3C, its `tracesPerSecond` and `domains` |
| `create_apm_integration` | Add one: `W3C_TRACE_CONTEXT` (traceparent and baggage, sent by JMeter, K6 and Playwright, sampled at an average rate) or a vendor kind (`DYNATRACE`, `APP_DYNAMICS`, `INSTANA`, JMeter only) |
| `update_apm_integration` | **Destructive** — replace the `tracesPerSecond` and `domains` of a W3C integration; a vendor integration is refused, delete it and create the one wanted |
| `delete_apm_integration` | **Destructive** — remove an integration; the runs launched after stop sending its headers |

### Analysis — bench reports

| Tool                                   | Purpose                                                                                                                                                                                                                                                                         |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `list_bench_reports_by_project`        | Every report of a project (metadata + url) — start here to find reportIds                                                                                                                                                                                                       |
| `get_bench_report`                     | Full report — polymorphic `items` (charts / tables / top / summary / …) + per-benchResult configs                                                                                                                                                                               |
| `get_bench_report_markdown`            | The whole report as one Markdown document — a header table with one column per run, then one section per item in report order. **Read a report with it first**, zoom with `get_report_*_values`. `buckets` / `top` (20 / 10 by default, 1..200) cap each chart and table; refused while a run's data is outdated |
| `get_bench_live_summary`               | Watch a bench result, running or ended: progress, hits/s, error %, p95 over the last windowMinutes and since the start, since the previous poll (since), slowest actions, error groups, alarms. Repeat while running; the stop is the user's (`stop_bench_result`)              |
| `update_bench_report`                  | Partial metadata edit — name / description / tags (items + configs untouched)                                                                                                                                                                                                   |
| `patch_bench_report`                   | **Destructive** — RFC 6902 JSON Patch over the full BenchReport entity (use `octoperf://schema/bench-report`). Metric-bearing items are validated against their allow-select descriptor as a pre-flight — an invalid metric `type`/`id`/filter is rejected with the violations. Answers with what changed — `addedItemIds`, `changedItemIds`, `removedItemIds`, `lastModified` — not the report |
| `delete_bench_report`                  | **Destructive** — drops the report and the benchResults no other report cites                                                                                                                                                                                                   |
| `create_trend_report_by_tags`          | TREND report anchored on one benchResult, other points picked by tag intersection on bench results                                                                                                                                                                              |
| `create_trend_report_by_name`          | TREND report anchored on one benchResult, other points picked by the SIMPLE report name of each run (EQUALS / CONTAINS / STARTS_WITH / ENDS_WITH, case-sensitive or not)                                                                                                        |
| `create_trend_report_by_creation_date` | TREND report anchored on one benchResult, other points picked by created-at window (fromMs / toMs epoch-ms, either bound optional)                                                                                                                                              |
| `create_comparison_report`             | COMPARISON report over 2 to 4 finished runs of one project — the backend lays out the report items with one metric per run. `benchResultIds` is the column order; optional `names` labels the columns instead of the automatic Run A / B / C / D. Static list: adding a run means another report. |
| `export_bench_report_pdf`              | Submit an async task that renders the report as a PDF (headless Playwright print). Returns a `taskId` to poll with `get_task_result`; on SUCCESS, the PDF is attached to the report's first benchResult — pull it via `list_bench_result_files` + `download_bench_result_file`. The layout is the report's own saved export config, not a parameter; optional `locale` / `timezone` decide how the page formats its numbers and timestamps (en-US / UTC otherwise). |
| `export_bench_reports_pdf`             | Same print, batched: ONE task renders several reports one after the other, up to the server's cap. Each report keeps its own layout, `locale` / `timezone` hold for the whole batch. `PARTIAL` on `get_task_result` means some reports failed. Prefer it over a loop of `export_bench_report_pdf`. |
| `download_bench_report_pdfs`           | Mint one presigned GET URL (single-use, ~5 min) pulling the PDFs printed for several reports as a single zip. A report with no printed PDF is absent from the archive; 404 when none has one. |
| `import_jtl_report`                    | Build a report out of JMeter result files the user ran themselves. Mints a presigned URL to POST a `.zip` of CSV JTL files to — up to 200 MB, the bytes bypass the MCP server. The POST stores the archive *and* starts the import: it answers `{taskId, benchResultId, reportName}`, so poll `get_task_result`, then find the report with `list_bench_reports_by_project`. **Read `octoperf://skills/jtl-import` before zipping.** |
| `get_report_data_status`               | Whether the report's runs hold their data in the format report queries read — sorts them into `upToDate` / `needsUpdate` / `updating` / `unknown`. A run in the previous format answers every metric query empty, so the value tools refuse rather than return zeros.             |
| `update_report_data`                   | **Destructive** — rewrites a run's stored data into the current format so the report becomes readable. One async `taskId` per run to poll with `get_task_result`. Ask the user first: it can take minutes on a large run. See `octoperf://skills/bench-reports`.                  |

### Analysis — report templates

A template is a saved report layout, reusable on any later run. It belongs to the **workspace**, so every project of that workspace shares the same list. A run can also be built from one up front — `run_scenario` and `schedule_scenario_once` / `_cron` take an optional `templateId`. See `octoperf://skills/bench-reports/references/report-templates`.

| Tool | Purpose |
|------|---------|
| `list_report_templates`              | Templates of the project's workspace — id, name, description, `itemCount`, url. Template ids are readable nowhere else. |
| `get_report_template`                | The template in full — its polymorphic `items` and its `configs`, what the page shows as "Report Contents". Required upstream of `patch_report_template`. |
| `patch_report_template`              | **Destructive** — RFC 6902 JSON Patch over the template (report items, per-metric colour / Apdex in each metric's own `configs`, template-wide `configs`). Schema: `octoperf://schema/bench-report-template`. Refuses a patch changing `id` / `workspaceId`; metrics are NOT allow-select validated (a template has no run). |
| `create_report_template_from_report` | Save an existing report as a template. The report is untouched. Filters naming the run's own infrastructure (`region`, `injectorId`, the run's own monitoring connections) are stripped and can take their report item with them — the answer carries `sourceItemCount` + `runSpecificFilterFields` to say what was lost. |
| `apply_report_template`              | **Destructive** — replaces a report's items with the template's, repointed at that report's run. No undo. Refused on a report comparing several runs (it would collapse to the first column) and on a template of another workspace. |
| `update_report_template`             | **Destructive** — rename / re-describe. The report items come from the source report, so re-extract to change them. |
| `delete_report_template`             | **Destructive** — drops the layout; the reports built from it keep their items. |

### Analysis — report item values

After `get_bench_report`, dispatch by the item's `@type` to read its aggregated values:

Each reader below that takes an item — and `get_report_item_allow_select` / `validate_report_item`
— takes either `itemId`, an item stored in the report, or `item`, an item's JSON stored nowhere.
Send `item` to read what no stored item carries (one series per transaction, a metric the report
does not chart) without writing the report: it passes the allow-select check `patch_bench_report`
runs, and the report's `lastModified` does not change. Never add an item, read it and remove it.

| Tool                                 | For item `@type`                                                                              | Returns                                                                              |
|--------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `get_report_table_values`            | `StatisticTableReportItem` (with optional `top`, highest first)                                | `TableValues`: `columns` (key, id, type, unit, filters) and `rows` in journey order, each `actionPath` → `values` (and `deltas` on a DELTA table) keyed by column `key` |
| `get_report_tree_values`             | `StatisticTreeReportItem` (`top` ranks highest first; per-VU breakdown for hybrid scenarios)   | `TreeValues`: `columns` and `rows` in journey order, each `virtualUserName` + `phase` + `actionPath`, its `parentPath`, → `values` keyed by column `key` |
| `get_report_top_values`              | `TopReportItem` (with optional from/to window, `buckets` and `top`)                           | `TopResult`                                                                          |
| `get_report_pie_values`              | `PieChartReportItem` (with optional `top`)                                                    | `PieValues`: `series`, one per item metric, naming its `metric` column               |
| `get_report_line_chart_values`       | `LineChartReportItem` / `PercentilesChartReportItem` (with from/to, optional `buckets`)       | `LineChartValues` (one series per item metric, naming its `metric` column; X = time, or the `xAxis` metric of the item) |
| `get_report_stacked_chart_values`    | `StackedChartReportItem` (with optional `buckets` and `top`)                                  | `StackedChartValues`: `metric` naming the item's one metric column, beside `points`  |
| `get_report_area_range_values`       | `AreaRangeChartReportItem` (with optional `buckets`)                                          | `AreaRangeResult` (curve + ref + rmse)                                               |
| `get_report_summary_values`          | `SummaryReportItem` / `BarChartReportItem` (with optional from/to)                            | `SummaryValues`: `columns` (key, id, type, unit, filters) and `values` keyed by column `key` |
| `get_report_insights`                | `InsightsReportItem` (with optional from/to window)                                           | `ReportInsights` (id + level + value + `unit` + drill-in report items); `unit` is `PERCENT`, `COUNT` of alarms for `THRESHOLD_ALARM` |
| `get_report_errors`                  | `ErrorsReportItem` (with optional from/to window)                                             | `List<BenchError>` (per-sample failures)                                             |
| `fetch_bench_error_http`             | One `BenchError` (`benchResultId` + `actionId` + `timestamp`)                                 | `(HttpRequestEntity, HttpResponseEntity)` of the failing sample                      |
| `count_bench_errors`                 | Hit metrics of one action: its `actionPath` (optional `virtualUserName`, `sampleSubType`, from/to) | `BenchErrorCount`: `errors`, the real count, never capped; `percent`, its share of the action's samples (0-100) |
| `get_report_threshold_alarms`        | `ThresholdAlarmReportItem` (with optional from/to window)                                     | `List<ThresholdAlarm>` (per-breach: severity, threshold, observed)                   |
| `get_report_textual_monitors`        | `TextualMonitorReportItem`                                                                    | `List<TextualCounterValue>` (string-valued monitor samples)                          |
| `get_report_load_generators_values`  | `LoadGeneratorsChartReportItem` (with from/to, optional `perInjector` and `buckets`)          | `LoadGeneratorsValues` (injectors + series, max over the LGs or one per LG)          |
| `get_report_monitors_table_values`   | `MonitorsTableReportItem` (with optional `top`)                                               | One row per monitor connection: `connectionId`, `description`, `agentId`, name, type, counter paths, alarm count, worst severity |
| `list_bench_load_generators`         | `LoadGeneratorsTreeReportItem` — the LG containers of the run                                  | `List<BenchLoadGenerator>` (one per LG container: region, host, VU count, start/end) |

### Analysis — report item editing

To change a report item's metrics/filters, resolve what's selectable, discover values, validate, then patch. See `octoperf://skills/report-item-editing`.

| Tool                             | Purpose                                                                                                                                              |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `get_report_item_allow_select`   | Resolve an item's allowed `sampleTypes`, `metricIdsBySampleType`, and per-tag-key `tagKeyConstraints` (offered/required, allowedValues, single, dependsOn) |
| `get_report_tag_keys`            | Tag keys (filter dimensions) indexed for a report's bench results + sample type                                                                       |
| `get_report_tag_values`          | Distinct values per tag key, optionally scoped by already-selected filters (e.g. `injectorId` values for a chosen `region`)                           |
| `validate_report_item`           | Validate an item's metrics against its allow-select descriptor → `ReportItemValidation` (`valid` + `violations`). `patch_bench_report` runs this too; send `item` to check an item before writing it. |

**Metric name semantics** — when reading report item metrics from any
`get_report_*_values` tool:

- `Hits` (and related rates: `Hits/s`, `Hits successful total`) count **HTTP/S samplers only**.
- `Hits (CONTAINER)` counts **everything else** — containers, logic actions (Loop / If / While …), JMeter plugins.
- For end-user actions, use `Hits`; for total VU activity (e.g. assessing whether a Loop completed), use `Hits (CONTAINER)`.

### Async tasks

| Tool              | Purpose                                            |
|-------------------|----------------------------------------------------|
| `get_task_result` | Poll any async OctoPerf task (e.g. correlation)    |

### Resources

| Tool            | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| `read_resource` | Read one of this server's resources by its URI (the guide, a playbook, a JSON Schema) when the client cannot read MCP resources itself; start with `octoperf://templates/agents-md` |

### Notifications

The **runtime alerting layer**: a notification fires a channel when a test run
reaches an event (started / ended / passed / failed / error), optionally
narrowed by filters. It pairs with `run_scenario` / `schedule_scenario_*`, and
`list_notifications_matching_scenario` previews which notifications a scenario's
runs will fire. One typed create/update tool per channel. Secrets (tokens /
webhook URLs / header values) are **write-only** — never returned, and must be
resent on update. The JIRA channel is multi-step: run the four `*_jira_*`
lookup tools (check → boards → statuses → transitions) to resolve the board /
status / transition ids, then `create_jira_notification`. Read
`octoperf://skills/notifications` first.

| Tool                                    | Purpose                                                                                     |
|-----------------------------------------|---------------------------------------------------------------------------------------------|
| `list_notifications_by_workspace`       | Notifications of a workspace (channel, events, filters summary, non-secret target)          |
| `get_notification`                      | One notification with its non-secret `details`                                              |
| `list_notifications_matching_scenario`  | Which notifications a given scenario's runs would fire                                       |
| `create_email_notification`             | Email channel (optional PDF and/or Markdown report attachment, with its locale and timezone)          |
| `create_slack_notification` / `_teams_` / `_google_chat_` / `_webex_` / `_http_` | Chat / webhook channels          |
| `create_xray_notification`              | Xray channel — imports each test's result into a Jira project (Cloud or Data Center); optional PDF and/or Markdown report as evidence |
| `create_testrail_notification`          | TestRail channel — posts each test's verdict as a case result, in a run; optional PDF and/or Markdown report attached to the result |
| `create_jira_notification`              | JIRA channel — comments on / transitions board issues on test events; optional PDF and/or Markdown report on each comment (multi-step, see below) |
| `check_jira_notification_connection`    | Validate a JIRA connection (open-world) — do this before the JIRA lookups                    |
| `list_jira_notification_boards`         | JIRA boards (+ their project) reachable with the connection (open-world)                     |
| `list_jira_notification_statuses`       | Statuses of a JIRA project — pick the source "To do" status (open-world)                     |
| `list_jira_notification_transitions`    | Transitions of a JIRA board — pick the pass/fail/error target columns (open-world)           |
| `update_<channel>_notification`         | **Destructive** — overwrite a notification (resend the write-only secret)                    |
| `update_xray_notification`              | **Destructive** — overwrite an Xray notification (resend the write-only secret)              |
| `update_testrail_notification`          | **Destructive** — overwrite a TestRail notification (resend the write-only API key)          |
| `delete_notification`                   | **Destructive** — permanently delete a notification                                          |
| `test_notification`                     | Send a real test message through the channel; a refusal fails with 400 and the channel's message (open-world; may be rate-limited per user) |

## Resources

The server publishes MCP resources alongside its tools. Load them via
`resources/read` whenever you need the matching context — schemas are
mandatory before writing a `patch_*` payload, skills are the deeper
playbook a workflow points at, and `templates/agents-md` is this very
file (so an agent can drop it at the user's project root).

A client that cannot read MCP resources reads each of them with `read_resource`.

### Templates

| URI                                | Mime               | Purpose                                                                                                 |
|------------------------------------|--------------------|---------------------------------------------------------------------------------------------------------|
| `octoperf://templates/agents-md`   | `text/markdown`    | This `AGENTS.md` — drop it at the user's project root to brief any CLI agent on how to drive the server |

### Skills (playbooks)

Read these as a system / context message before tackling the matching
workflow — they carry the failure catalogues and classification tables
that the workflow TL;DRs omit.

| URI                                            | Mime            | Purpose                                                                                                                                                                                                                                          |
|------------------------------------------------|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `octoperf://skills/auto-correlation`           | `text/markdown` | Playbook: fix a VU whose validation fails on dynamic values (CSRF tokens, sessions, signed URLs)                                                                                                                                                 |
| `octoperf://skills/validation-triage`          | `text/markdown` | Playbook: triage a VU with many validation failures, group by root cause, fix one per group                                                                                                                                                      |
| `octoperf://skills/scenario-diagnosis`         | `text/markdown` | Playbook: investigate a poor / failing scenario run (global metrics → drill-in → verdict)                                                                                                                                                        |
| `octoperf://skills/bench-reports`              | `text/markdown` | Reading guide: report item-by-report item mapping to the right `get_report_*_values` tool, semantic gotchas (Hits vs CONTAINER, trend report DELTA, Playwright row types)                                                                                  |
| `octoperf://skills/report-item-editing`        | `text/markdown` | Editing guide: allow-select-driven workflow to change a report item's metrics/filters (`get_report_item_allow_select` → `get_report_tag_keys`/`get_report_tag_values` → `validate_report_item` → `patch_bench_report`)                               |
| `octoperf://skills/real-browser-probe`         | `text/markdown` | Playbook: compose a hybrid scenario (N×JMeter for load + 1×Playwright probe) for user-perceived metrics during a bench                                                                                                                           |
| `octoperf://skills/scheduling`                 | `text/markdown` | Playbook: schedule a scenario one-shot or cron — Unix 5-field UTC format (NOT Quartz), timezone conversion, pause/resume/delete lifecycle                                                                                                        |
| `octoperf://skills/export-bench-report-pdf`    | `text/markdown` | Playbook: export a benchReport as PDF via the async print task (submit → poll `get_task_result` → download from the first benchResult)                                                                                                           |
| `octoperf://skills/async-polling`              | `text/markdown` | Reference: how to poll OctoPerf async ops (validate, run, export, correlate) — sleep cadence `expected_duration / 10` clamped `[3s, 60s]`, terminal conditions per status tool, anti-patterns (tight loop, `get_bench_status` as terminal check) |
| `octoperf://skills/onpremise-agent`            | `text/markdown` | Playbook: run load tests from your own machines — model a provider as a localized VU capacity, size it, create it, install one agent per machine, manage locations/agents; the one-agent-per-machine rule and the rename/remove-location → reinstall flow |
| `octoperf://skills/workspace`                  | `text/markdown` | Playbook: what a workspace scopes (members, providers/agents, notifications) vs what a project scopes; members by e-mail and the four roles; the two last-admin rules; adding a member is not an invitation; creating is free, deleting goes through the platform admin or support |
| `octoperf://skills/notifications`              | `text/markdown` | Playbook: manage workspace notifications — pick channel (email/Slack/Teams/Google Chat/Webex/HTTP/JIRA/Xray/TestRail) → events → filters → test; write-only secrets, resend on update; JIRA multi-step lookup flow                                             |
| `octoperf://skills/monitoring`                 | `text/markdown` | Playbook: monitor servers during a run — pick an UP agent that reaches the target, create a monitor per type, then configure counters/applications (create-then-configure: `list_monitor_applications` → `preview_monitor_counters` → `update_monitor_counters`, select by path or `"*"` pattern); synchronous connection check; the self-contained SLA monitor |
| `octoperf://skills/scenario-composition`      | `text/markdown` | Playbook: build or reshape a scenario's userProfiles — the four load shapes and their millisecond fields, one engine per VU type, setUp/tearDown as profile settings, create-then-patch; plus **Pass Criteria** — what says the run passed, why none of it is stored on the scenario, and the derivation that reads the ones a test already has |
| `octoperf://skills/live-load-investigation`  | `text/markdown` | Playbook: find the breaking point in one running standard test by changing its load step by step (`set_live_load_target`, `scale_live_load`, `hold_live_load`), the live load margin to declare before the run, the saturation signs in the live summary, and the limits of the live tools |
| `octoperf://skills/apm-trace-investigation`    | `text/markdown` | Playbook: correlate a slow request of a report with its traces in an APM (W3C Trace Context) — the baggage that joins them, the fast and slow trace to compare, the dominant span, the evidence for the developer, the check of the fix          |
| `octoperf://skills/blazemeter-migration`       | `text/markdown` | Playbook: migrate BlazeMeter tests — **you** call the BlazeMeter API with the user's own keys (OctoPerf servers never do, and never receive one), inventory the account and give a per-`scriptType` verdict before writing anything, bring the JMeter and Taurus tests across with their data files, turn each test's `executions` load profile into a scenario, and report what has no equivalent (Gatling/Locust/Selenium scripts, multi-tests, mock services, thresholds) |
| `octoperf://skills/loadrunner-migration`       | `text/markdown` | Playbook: migrate a LoadRunner VuGen script and its Controller scenario — read the portability verdict before committing (a script can be `QTWeb` and send nothing at all: its calls are C), import, then work the `unconverted` list kind by kind (hand-written C, conditions reading C locals, recorded cookies, parameterised servers, loop bounds, load generators, the pace between iterations, the parameters and dates a script writes, the credentials on a server, the SLA profiles to attach, the emulated network a group sat on). **Mandatory before importing**: the entries say what happened, the skill says what to do |
| `octoperf://skills/gatling-migration`          | `text/markdown` | Playbook: convert Gatling simulations (Java, Scala, Kotlin) to K6 Virtual Users — read the portability verdict first, rebuild the injection as a closed load (an open step is users only when the scenario loops), rewrite the DSL construct by construct, then work the `unconverted` list (session code, XPath, embedded resources, non-HTTP protocols, external libraries). **Mandatory before converting** |
| `octoperf://skills/neoload-migration`          | `text/markdown` | Playbook: migrate a NeoLoad project — read the portability verdict before committing, import, then work the `unconverted` list kind by kind (plugin dialogs, NeoLoad JavaScript, try/catch, waits, pushed and played requests, SOAP envelopes, container draws, monitors, SLA profiles). **Mandatory before importing**: the entries say what happened, the skill says what to do |
| `octoperf://skills/katalon-migration`          | `text/markdown` | Playbook: migrate a Katalon Studio project — choose with the user the journeys worth a load test, import (Web Service test cases as HTTP VUs, Web UI ones as Playwright VUs, one scenario with a provider), then work `assessment.unconverted` kind by kind (Groovy code and listener tooling, checks, test objects built at run time, encrypted texts, data read from outside the project, the real-browser users a scenario asks for). **Mandatory before importing** |
| `octoperf://skills/har-recording`              | `text/markdown` | Playbook: build a VU from real browser traffic — drive the recording with Playwright and emit its container timeline (both automatic container strategies collapse on a scripted capture), `content: 'embed'` never `'attach'`, POST the HAR and the timeline as two parts; plus what to tell a user recording by hand in Firefox / Chrome / Fiddler / Charles |
| `octoperf://skills/jtl-import`                 | `text/markdown` | Playbook: turn JMeter result files into an OctoPerf report — the `.zip`-of-CSV rule and the ten mandatory columns, the two default JMeter settings that pass the check and still ruin the report (date `timestamp_format`, `sample_count=false` so an uncaught 500 imports as a success), one JTL per thread group, and what the report cannot hold |
| `octoperf://skills/sla`                        | `text/markdown` | Playbook: Design SLA profiles — separating them from `create_sla_monitor`, the threshold-group model (severity, OPEN/CLOSED range bounds, occurrence-count vs millisecond hold), create-then-patch with sourced defaults, JSON Patch recipes, and the attach step without which nothing fires |
| `octoperf://skills/octopet-demo`               | `text/markdown` | Playbook: run a demo of the full loop on OctoPet, the public demo shop: its sample VU, a one-generator scenario, a run on the path that fails on purpose, the SLA alarms and errors, each failure named by its signature and its fix, then back to the healthy path                           |

### JSON Schemas (mandatory before any `patch_*`)

Every schema is JSON Schema 2020-12 generated from the matching Java
class. The `oneOf` branches list every polymorphic subtype with its
`@type` discriminator and required fields — the LLM must keep those
intact when building a JSON Patch, otherwise the server's round-trip
Jackson validation rejects the payload. Rejection messages are
actionable: they identify the failing operation (index, op kind,
path) and the JSON pointer of the schema mismatch, with a specific
hint pointing back to the matching `octoperf://schema/*` resource
when the `@type` discriminator is invalid or missing — read the
error and retry with the same patch corrected.

> **Booleans default to `false` when adding a node.** When a `patch_*`
> op *adds* a node (e.g. an action into `children`), any boolean field
> you omit deserializes to `false` — and the round-trip validation does
> **not** flag it. So an action added without `"enabled": true` is
> created **disabled** and silently does nothing at run time. Always set
> `"enabled": true` explicitly on inserted actions (the JSON field is
> `enabled`, not `isEnabled`), and set any display / behaviour flags you
> actually want rather than relying on defaults.

| URI                                       | Mime               | Use it before                                                                                                                                                                    |
|-------------------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `octoperf://schema/vu`                    | `application/json` | `patch_virtual_user` — full polymorphic Action / Extractor / Assertion / PostProcessor tree                                                                                      |
| `octoperf://schema/scenario`              | `application/json` | `patch_scenario` — `userProfiles` with polymorphic load shapes + engine settings                                                                                                 |
| `octoperf://schema/bench-report`          | `application/json` | `patch_bench_report` — polymorphic report items in `items` + per-benchResult `configs`                                                                                                |
| `octoperf://schema/variables`             | `application/json` | Constructing a polymorphic `Variable` payload manually (Constant / Counter / Random / CSV / Secret / List)                                                                       |
| `octoperf://schema/correlation-rules`     | `application/json` | Constructing a `CorrelationRule` payload (nested polymorphic extractor + InjectionRule) — `create_correlation_rule` takes typed params, so only needed for advanced custom rules |
| `octoperf://schema/injection-rules`       | `application/json` | The 8 `InjectionRule` subtypes (header name/value, query-param name/value, post-param name/value, request path, post body) — sub-schema of `correlation-rules`                   |

### HTTP fallback (clients that can't read MCP resources)

Some hosts (e.g. the claude.ai web client) call tools but don't read
MCP resources. Every schema above is therefore **also served as plain
JSON over HTTP**, unauthenticated, under `/mcp/public/schema/`. The
path mirrors the resource URI — `octoperf://schema/vu` →
`https://api.octoperf.com/mcp/public/schema/vu.json` (swap the origin
for a self-hosted server). Bodies are byte-identical to the MCP
resource.

| HTTP URL                                                       | Mirrors                               |
|----------------------------------------------------------------|---------------------------------------|
| `https://api.octoperf.com/mcp/public/schema/vu.json`           | `octoperf://schema/vu`                |
| `https://api.octoperf.com/mcp/public/schema/scenario.json`     | `octoperf://schema/scenario`          |
| `https://api.octoperf.com/mcp/public/schema/bench-report.json` | `octoperf://schema/bench-report`      |
| `https://api.octoperf.com/mcp/public/schema/variables.json`    | `octoperf://schema/variables`         |
| `https://api.octoperf.com/mcp/public/schema/correlation-rules.json` | `octoperf://schema/correlation-rules` |
| `https://api.octoperf.com/mcp/public/schema/injection-rules.json`   | `octoperf://schema/injection-rules`   |
| `https://api.octoperf.com/mcp/public/schema/sla-profile.json`  | `octoperf://schema/sla-profile`       |

## Documentation

The tools, skills and schemas above cover what the MCP server can do.
For anything else — what a setting means, a limit, a UI screen, an
on-premise installation step, what changed in a release — read the
OctoPerf documentation instead of answering from memory: training data
may describe an older OctoPerf version.

The documentation is published for LLMs:

| URL                                          | Content                                                                 |
|----------------------------------------------|-------------------------------------------------------------------------|
| `https://api.octoperf.com/doc/llms.txt`      | Index: every page with a one-line description, grouped like the menu    |
| `https://api.octoperf.com/doc/<page>.md`     | One page as Markdown: the page URL without its trailing `/`, plus `.md` |
| `https://api.octoperf.com/doc/llms-full.txt` | All pages in one file (~1.8 MB) — too large for most contexts, avoid it |

For example, `https://api.octoperf.com/doc/runtime/scheduler/` is
available as `https://api.octoperf.com/doc/runtime/scheduler.md`.

How to use it:

1. Read `llms.txt` once per session and pick the page(s) matching the question.
2. Fetch the `.md` of those pages only.
3. Answer from the page, and give the user the page URL (without `.md`) as the source.

Self-hosted Enterprise servers serve the documentation of their own
version under `/doc/` (e.g. `https://octoperf.example.com/doc/llms.txt`).
Prefer it over `api.octoperf.com` when connected to such a server. The
links inside `llms.txt` point to `api.octoperf.com`: fetch the same path
on the self-hosted host.

Reading the documentation requires a web fetch capability on the client
side. Without one, rely on the tools, skills and schemas, and point the
user to the documentation URL.

## Recommended workflows

Each workflow is a quick-start TL;DR. For deeper playbooks (failure
catalogues, classification tables, log signatures, …) read the matching
MCP skill resource via `resources/read` — the server publishes them at
`octoperf://skills/*`:

| MCP resource URI                       | When to load                                                                                                                                 |
|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `octoperf://skills/workspace`          | About to add someone to a workspace, change what they can do, or create a workspace                                                          |
| `octoperf://skills/auto-correlation`   | A VU validation fails on session / token / signed-URL replay (workflow 2)                                                                    |
| `octoperf://skills/validation-triage`  | A VU validation has many failures and you need to triage by root cause (workflow 3)                                                          |
| `octoperf://skills/scenario-diagnosis` | A scenario run produced bad / failing metrics and the user wants to know why (workflow 5)                                                    |
| `octoperf://skills/live-load-investigation` | The user wants to know how many users the system takes, where it breaks, or whether a level is stable — before creating the scenario, since the margin is set before the run |
| `octoperf://skills/apm-trace-investigation` | A request is slow and the user wants to know why, or what to give the developers — needs W3C Trace Context on before the run |
| `octoperf://skills/sla`                | Creating or editing an SLA profile, or explaining which SLA band a run breached                                                               |
| `octoperf://skills/async-polling`      | About to wait on a `taskId` or `benchResultId` (load test, validation, PDF, correlation) — defines the sleep cadence and terminal conditions |
| `octoperf://skills/har-recording`      | About to record browser traffic, or to import a HAR someone recorded                                                                        |
| `octoperf://skills/jtl-import`         | About to import JMeter JTL result files rather than run a test                                                                              |
| `octoperf://skills/k6-scripting`       | About to write, import or edit a K6 script — variables (`__ENV`, `./octoperf.js`), the per-container CSV split, the reserved file names     |
| `octoperf://skills/octopet-demo`       | About to demo the loop on the public OctoPet shop, or to diagnose a failing run there: sample, scenario, run, report, failure signatures    |

A long skill keeps its detail in references: each one is a resource
`octoperf://skills/<slug>/references/<ref>`, linked from the skill where it is needed. Read a
reference only when the skill points you to it.

On a run longer than a few minutes, pass `buckets` (e.g. 60) to the `get_report_*_values`
tools that take it: without it, a series holds every sampling interval.

### 1. Import → validate → fix → run

1. `import_*_virtual_user` (HAR, JMX, Postman, …) → returns the new VU id.
2. `sanity_check_virtual_user` → catches static issues with zero credit cost. Fix anything flagged.
3. `validate_virtual_user` → starts a 1-user functional run on the Virtual User's saved provider/location, or on the ones you pass.
4. Poll `get_virtual_user_validation` until `finished=true` (see `octoperf://skills/async-polling` for cadence — ~5s between calls).
5. If failures: `get_virtual_user_validation_index` lists the runs of every action by name, the failing ones with `failedTimestamps`; for each, `get_validation_failure_detail` shows the four HTTP entities so you can diagnose. Apply correlation rules or edit variables / servers as needed.
6. Loop steps 3-5 until clean, then `sanity_check_scenario` on the scenario (fix every ERROR), then `run_scenario` and poll `get_bench_result` until `state ∈ {FINISHED, ABORTED, ERROR}` (use `get_bench_status` for progress display only; see `octoperf://skills/async-polling`); while it runs, `get_bench_live_summary` tells whether it should go on, the stop staying the user's call (`stop_bench_result`); once FINISHED, read the default report with `get_bench_report_markdown`, then zoom on an item with its `get_report_*_values` tool.
7. While the run is RUNNING, `get_live_load_state` tells what each profile can still reach, `set_live_load_target` (users of one user profile), `hold_live_load` (one user profile kept where it is), `scale_live_load` (the users of every profile, by a percent) and `extend_live_load` (longer run) change its load, bounded by the scenario's live load range (`octoperf://skills/scenario-composition`), after the user confirms; `list_live_load_commands` gives the changes sent so far. To find the breaking point in one test, read `octoperf://skills/live-load-investigation` before creating the scenario.

### 2. Auto-correlation a HAR-imported VU

> Full playbook: `octoperf://skills/auto-correlation`.

Replays often fail because session tokens, CSRF inputs, or signed URLs
captured during recording are stale on the next run. Use this recipe:

1. Validate the VU; confirm failures look like correlation issues (`401`, `403`, signature mismatches, server-side state errors).
2. `list_correlation_frameworks` → pick the framework matching the target stack (SAML / OAuth / Token / …).
3. `add_correlation_framework_to_project` → adds the preset's missing rules to the project and returns them, with `alreadyPresent` naming those it skipped; then `apply_correlations_to_virtual_user` on the VU, and poll `get_task_result` with its task id. On `PARTIAL`, the message names each rule that did not run: fix it (`octoperf-auto-correlation`) and apply again.
4. Re-validate. For values the preset doesn't catch, write a regex rule with `create_correlation_rule`, then `apply_correlations_to_virtual_user` with that rule's id in `correlationRuleIds`.

### 3. Triage validation failures across a VU

> Full playbook: `octoperf://skills/validation-triage` — includes the KO/OK matrix, the sanity-check message catalogue, and the engine-level-failure branch (read `jmeter.log` when there are no HTTP entities to read).

When validation has many failures, don't read them all serially:

1. `get_virtual_user_validation_index` → action-by-action runs, named, with their failed timestamps.
2. Group by error category (auth, missing variable, server error, body mismatch).
3. Drill into the *first* representative of each group with `get_validation_failure_detail` and `fetch_validation_http_body`.
4. Apply one fix (a correlation rule, a variable, an HTTP server timeout) → re-validate → confirm the whole group cleared.

### 4. Parameterize from a CSV

1. `upload_project_file` → upload the CSV.
2. `create_csv_variable` referencing that file, with the column names.
3. Re-import / edit the VU to bind action fields to `${variableName}` references — in a K6 script, `row('<variableName>')` instead (`octoperf://skills/k6-scripting`).
4. Validate.

### 5. Diagnose a failing / underperforming scenario run

> Full playbook: `octoperf://skills/scenario-diagnosis` — includes the global-metrics classification table, jmeter.log signature catalogue (planned stop vs killed by infra vs stall abort), per-sample network-failure signatures (SSLException / SocketTimeoutException / …), the smoke-vs-load error-rate heuristic, and the load-generator-overload trust caveat.

1. `get_bench_status(benchResultId)` → confirm the run is terminal (FINISHED / ABORTED / ERROR) before reading metrics.
2. Find the report tied to the run via `list_bench_reports_by_project(projectId)` filtered on `benchResultIds`.
3. `get_bench_report_markdown(reportId)` → the whole report in one read: the runs' header, then every item's numbers; an item it does not render yet names its id for `get_report_*_values`.
4. Classify the run (high errors / climbing p95 / flat throughput / stopped early) → drill into the matching report item (`get_report_top_values` / `get_report_errors` / `get_report_insights`; after `get_report_errors`, `count_bench_errors` gives an action's real error count) or read `jmeter.log` via `list_bench_result_files` + `read_bench_result_file_lines`.
5. To see where iterations stopped, read the run's journey and its drop-offs: `get_report_tree_values` with an inline tree item of `HITS_TOTAL` and `ERRORS_TOTAL` (`octoperf://skills/bench-reports/references/journey-drop-offs`).
6. Surface a verdict + 2-3 metric snippets + a single next step.

## Safety conventions

- Tools marked **Destructive** in this guide consume credits or delete data. Always confirm with the user (PR-style summary, expected impact) before invoking them. Name the account the work will be done as — `get_current_user` — in that confirmation.
- `run_scenario` is the most expensive — it triggers a real load test on the configured providers. Never call it as part of an exploratory chain; only when the user explicitly asks to run. Call `sanity_check_scenario` first — a scenario with an ERROR is refused before any credit is consumed — then `get_scenario_matching_plans` as a pre-flight: an empty list means no plan can host the scenario (use `list_active_subscriptions` to see which cap is binding); a non-empty list confirms the run is launchable as configured.
- `validate_virtual_user` does not consume credits, but it still spins up a load generator and takes time — batch fixes and re-validate once, not after every micro-edit.
- Imports overwrite nothing: each `import_*` creates a *new* VU. Use `update_*` / `delete_*` if you want to edit in place.

## Conventions

- IDs are opaque strings. Never construct them by hand; always read them from a `list_*` or a previous tool result.
- Rights are per workspace, not per account: read the `role` on the workspace you are about to write to rather than assuming the one you hold elsewhere. `CUSTOM` is a fine-grained access only the web UI edits — assume nothing from it.
- Listings always include a `url` deep-link to the OctoPerf UI. Render it when you summarize a list for the user.
- Most read tools are safe and idempotent. Prefer `list_*` / `get_*` before any mutation.
- Long-running operations (`apply_correlations_to_virtual_user`, validation, scenario run) all return ids you can poll with the matching `get_*_status` / `get_task_result` tool. Don't busy-loop; poll on a sensible interval and let the user know when it completes.

## See also

- OctoPerf support: <mailto:support@octoperf.com>
- OctoPerf docs: <https://api.octoperf.com/doc>
- OctoPerf blog: <https://blog.octoperf.com>
- OctoPerf tutorials: <https://www.iorad.com/help-center/159034?roleId=7490>
- Claude Code plugin marketplace: <https://github.com/OctoPerf/octoperf-claude-plugins>
