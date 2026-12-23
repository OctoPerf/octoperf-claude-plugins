# OctoPerf — Claude Code plugins

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![MCP docs](https://img.shields.io/badge/docs-MCP%20server-6c47ff.svg)](https://api.octoperf.com/doc/mcp/)
[![smithery badge](https://smithery.ai/badge/octoperf/octoperf)](https://smithery.ai/servers/octoperf/octoperf)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522octoperf%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.octoperf.com%252Fmcp%2522%257D)

Claude Code [plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
for the [OctoPerf](https://octoperf.com) load-testing platform.

> **Not using Claude Code?** The OctoPerf MCP server is a hosted, client-agnostic
> remote server (`https://api.octoperf.com/mcp`, Streamable HTTP, OAuth 2.1 — no
> API key). It works with **any MCP client**. This repo is just the one-step
> Claude Code entry point — see [Other clients](#other-clients) below.

This repo distributes one plugin (`octoperf`) that:

- registers the hosted **OctoPerf MCP server** (`https://api.octoperf.com/mcp`,
  Streamable HTTP, OAuth 2.1 + PKCE + DCR — no API key);
- installs twenty-six workflow **skills** that drive the MCP tools end-to-end
  (recording & import, K6 scripting, migration from BlazeMeter / Gatling /
  Katalon / LoadRunner / NeoLoad, correlation, validation, scenario composition,
  live load, SLAs, monitoring, APM traces, bench reports, scheduling,
  notifications, on-premise agents, workspaces…);
- ships an `AGENTS.md` reference describing every MCP tool the server
  exposes.

## Install

```text
/plugin marketplace add OctoPerf/octoperf-claude-plugins
/plugin install octoperf@octoperf
```

The first MCP call opens a browser for OAuth login on `api.octoperf.com`.
Revoke at any time from **Account → Connected applications** on OctoPerf.

## What you get

| Component             | Location                                | Purpose                                                            |
|-----------------------|-----------------------------------------|--------------------------------------------------------------------|
| MCP server            | `plugins/octoperf/.mcp.json`            | Tools to manage workspaces, projects, VUs, scenarios, bench results |
| AGENTS.md             | `plugins/octoperf/AGENTS.md`            | Full MCP tool catalogue (also served as `octoperf://templates/agents-md`) |
| Skills                | `plugins/octoperf/skills/*/SKILL.md`    | Workflow recipes invoked on natural-language triggers              |
| Skill references      | `plugins/octoperf/skills/*/references/*.md` | Details a skill opens only when it needs them                  |

## Skills

| Skill                              | Triggers on                                                           |
|------------------------------------|-----------------------------------------------------------------------|
| `octoperf-har-recording`           | "record my application", "capture a HAR", "import this .har"          |
| `octoperf-jtl-import`              | "import my JTL", "analyse these JMeter results"                       |
| `octoperf-k6-scripting`            | "import my K6 script", "run my k6 test on OctoPerf"                   |
| `octoperf-blazemeter-migration`    | "migrate from BlazeMeter", "convert my Taurus test"                   |
| `octoperf-gatling-migration`       | "migrate from Gatling", "convert my Gatling simulation"               |
| `octoperf-katalon-migration`       | "migrate from Katalon", "import my Katalon project"                   |
| `octoperf-loadrunner-migration`    | "migrate from LoadRunner", "convert a .usr script"                    |
| `octoperf-neoload-migration`       | "migrate from NeoLoad", "convert a .nlp project"                      |
| `octoperf-auto-correlation`        | "correlate the VU", "fix replay errors", "401/403 on replay"          |
| `octoperf-validation-triage`       | "the validation is red", "lots of errors after import"                |
| `octoperf-scenario-composition`    | "build a scenario", "ramp-up / load shape", "user profiles"           |
| `octoperf-sla`                     | "define an SLA", "fail the test if response time > X"                 |
| `octoperf-monitoring`              | "monitor my servers during the test", "add a database monitor"        |
| `octoperf-scenario-diagnosis`      | "the load test failed", "why are response times so high"              |
| `octoperf-live-load-investigation` | "find the breaking point", "how many users can it take"               |
| `octoperf-apm-trace-investigation` | "why is this request slow", "find the traces of the slow requests"    |
| `octoperf-bench-reports`           | "what's the right tool for this widget", widget metric questions      |
| `octoperf-report-item-editing`     | "change the metrics of this report widget", "add a filter"            |
| `octoperf-export-bench-report-pdf` | "export the report as PDF", "print the bench report"                  |
| `octoperf-real-browser-probe`      | "EUM probe", "Playwright probe", "TruClient equivalent"               |
| `octoperf-scheduling`              | "schedule the scenario", "run every weekday at 8am"                   |
| `octoperf-notifications`           | "notify Slack when a test fails", "open a JIRA ticket on failure"     |
| `octoperf-onpremise-agent`         | "run from my own machines", "install an on-premise agent"             |
| `octoperf-workspace`               | "add someone to the workspace", "change member permissions"           |
| `octoperf-octopet-demo`            | "demo", "OctoPet", "a failing shop to diagnose"                       |
| `octoperf-async-polling`           | invoked automatically by any skill that has to poll a `taskId` result |


## Other clients

The MCP server is not Claude-specific. To connect Claude.ai, Claude Desktop,
Cursor, ChatGPT, Codex, Gemini CLI, GitHub Copilot — or any other MCP client —
see the **[MCP server documentation](https://api.octoperf.com/doc/mcp/)**. Most
clients just need the server URL `https://api.octoperf.com/mcp`.

## License

Apache-2.0
