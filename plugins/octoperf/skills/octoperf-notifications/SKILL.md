---
name: octoperf-notifications
description: Use when managing OctoPerf workspace notifications — alerting a channel when a test run starts, ends or fails. Triggers on "notify Slack when a test fails", "send an email at the end of each run", "open a JIRA ticket on failure", "add a Teams / Google Chat / Webex / webhook notification", "which notifications would fire". Covers channel → events → filters → test, write-only secrets (resend them on every update) and the multi-step JIRA lookup flow. Requires the OctoPerf MCP server.
---

# Workspace notifications — channel + events + filters playbook

Manage a workspace's load-test **notifications** — OctoPerf's **runtime
alerting layer**. A notification fires a **channel** (email, Slack, Teams,
Google Chat, Webex, HTTP webhook, JIRA, Xray or TestRail) when a performance **test run**
reaches a chosen event (started / ended / passed / failed / error), optionally
narrowed by **filters**. Their only job is to tell people about test-run
outcomes (JIRA additionally comments on / transitions board issues), so
they belong to the runtime side of OctoPerf: they pair with `run_scenario` and
`schedule_scenario_*`, and a scenario surfaces the notifications that will fire
for its runs (`list_notifications_matching_scenario`). Read this before creating
or updating one.

## Mental model

A notification = **channel** + **events** (>=1) + **filters** (optional).

- **Channel** — where the message goes. One typed create tool per channel:
  `create_email_notification`, `create_slack_notification`,
  `create_teams_notification`, `create_google_chat_notification`,
  `create_webex_notification`, `create_http_notification`,
  `create_xray_notification`, `create_testrail_notification`,
  `create_jira_notification` (multi-step — see Workflow 4).
- **Events** (`eventIds`, at least one): the names the `eventIds` input schema of the
  tool lists (started, ended, passed, failed, error).
- **Filters** (optional) restrict *which* tests fire it. Omit → fires for every
  test in the workspace.

## Secrets are write-only

Tokens, webhook URLs and HTTP header values are **write-only**: you supply them
in plaintext on create, and they are **never returned** by `get_notification` /
`list_notifications_by_workspace` (only a non-secret `target` marker and a
`details` map of non-secret attributes). Consequence: **on update you must
resend the secret** — an update overwrites the whole notification and cannot
preserve a secret it cannot read back.

## Filters shape

Pass an optional flat `filters` object; any omitted part means "no such filter":

```
filters: {
  scenarioName?:        { search: "...", matchType?: CONTAINS|EQUALS|EQUALS_IGNORECASE|CONTAINS_IGNORECASE|STARTS_WITH|ENDS_WITH },
  testDurationMinutes?: { min?: <n>, max?: <n> },
  concurrentUsers?:     { min?: <n>, max?: <n> }
}
```

`matchType` defaults to `CONTAINS`. A range with only `min` means "at least",
only `max` means "at most".

## Workflow 1 — create and test a notification

1. `list_workspaces` → pick the workspace.
2. Pick the channel and call its `create_*_notification` tool with
   `workspaceId`, the channel secret/target, `eventIds` (>=1), optional `filters`
   and optional `options`. The `options` take the same fields on every report
   channel (email, Jira, Xray, TestRail), all optional: `attachPdfReport: true`
   prints the bench report as a PDF and attaches it (Xray: as evidence; TestRail:
   to the result), `attachMarkdownReport: true` attaches it as `<report name>.md`,
   `locale` (default `en-US`) is the report's locale and `timezone` (default `UTC`)
   the timezone of its dates. Both flags default to false: an omitted one attaches
   nothing, and the message still carries the verdict and the report link. An
   update overwrites the whole notification, so pass `options` again to keep them.
   `get_notification` returns them in `details` (`attachPdfReport`,
   `attachMarkdownReport`, `locale`, `timezone`): read them back before an update.

   For TestRail, `target.caseId` is optional. Given, every result goes to that
   case. Omitted, OctoPerf finds or creates one case per scenario, with the
   reference `octoperf:scenario:<scenarioId>`, in a section `OctoPerf`, with the
   type Performance when it exists, so one notification serves the whole
   workspace; give `suiteId` then when the project holds several suites. A given
   `runId` that does not take every case gets the case added, and a closed run
   is refused. `test_notification` creates nothing: it reads the project, the
   suite and the case it is given.

   For Xray, a `target.testEnvironment` the Jira project does not know yet is
   created with the first test execution. `test_notification` creates nothing:
   it reads the project, and checks that the `testKey` and the `testPlanKey`,
   when given, exist and are a test and a test plan.
3. `test_notification(notificationId)` sends a **real** dummy message through
   the channel so the user can confirm it is wired correctly. When the channel
   itself refuses it (an unknown Xray Cloud project, test or test plan, an unknown
   Xray Data Center test, several TestRail suites, an invalid Xray key, a URL
   written as a loopback, unspecified, link-local or cloud metadata address, or as
   `localhost`), the call fails with HTTP 400 and the channel's message, secrets
   masked: show it to the user, fix the notification, test again. When OctoPerf
   cannot reach the target, a connection or HTTP failure (an unreachable webhook,
   wrong credentials answered by a 401 or a 403, a name or a redirect resolving to
   such an address), or an unknown TestRail project or case, or an unknown Xray
   Data Center project or test plan, the call fails with HTTP 400 and one generic
   message asking to check the URL, the credentials and that OctoPerf can reach it.
   The precise reason is only in the server log, not in the answer: do not guess
   it, have the user check those three points, then test again. JIRA posts its
   comment asynchronously, so its failures do not show here. The server may rate
   limit it per user (HTTP 429).
4. Reachability: Teams / Google Chat / HTTP webhook URLs must be reachable
   **from OctoPerf's servers** (public internet on SaaS). Loopback (`127.x`,
   `localhost`, `[::1]`), `0.0.0.0`, link-local (`169.254.x`, `fe80::`) and cloud
   metadata addresses are refused at save when written as an address or as
   `localhost`; at connection they are refused even through a name or a redirect,
   unless OctoPerf reaches the target through a proxy. Private ranges stay allowed.

## Workflow 2 — inspect what exists / what would fire

- `list_notifications_by_workspace(workspaceId)` — all notifications, secret-free.
- `get_notification(notificationId)` — one, with its non-secret `details`, which
  carry the report settings of an email, Jira, Xray or TestRail notification.
- `list_notifications_matching_scenario(workspaceId, scenarioId)` — the
  **scenario ↔ notification link** (the same set the scenario page shows):
  which notifications a given scenario's runs would fire (by their filters).
  Run it **before launching (`run_scenario`) or scheduling
  (`schedule_scenario_*`) a scenario** to confirm the right people will hear
  about the outcome. If it returns empty, consider adding a `TEST_FAILED` /
  `TEST_ERROR` notification so runs don't fail silently.

## Workflow 3 — update / delete

- `update_<channel>_notification(notificationId, …)` **overwrites the whole
  notification** (events, filters, channel config). Same params as the matching
  create **plus** `notificationId`. **Resend the secret** — it is write-only.
  Use the SAME channel's update tool as the notification's channel.
- `delete_notification(notificationId)` — permanent, cannot be undone.

## Workflow 4 — JIRA notifications (multi-step)

A JIRA notification comments on the issues in a board's source status column
when the chosen events fire, and (for Passed / Failed / Error) transitions them
to a target column. It needs board / status / transition **ids** that only JIRA
knows, so build the config step by step with the read-only lookup tools before
calling `create_jira_notification`:

1. `check_jira_notification_connection(connection)` → confirm `reachable: true`.
   The `connection` is `{ url, connectionType, email?, apiKey }`:
   - `JIRA_CLOUD` — `url` ends in `.atlassian.net`, `email` = account email,
     `apiKey` = API token.
   - `JIRA_DATA_CENTER_BASIC` — `email` = username, `apiKey` = password.
   - `JIRA_DATA_CENTER_ACCESS_TOKEN` — no `email`, `apiKey` = personal access token.
2. `list_jira_notification_boards(connection)` → pick a board; keep its
   `boardId` **and** `projectId` (the project is derived from the board).
3. `list_jira_notification_statuses(connection, projectId)` → pick the source
   "To do" `statusId`.
4. `list_jira_notification_transitions(connection, boardId)` → pick the
   `passTransitionId` / `failTransitionId` / `errorTransitionId` for whichever
   of TEST_PASSED / TEST_FAILED / TEST_ERROR you enable. (Transitions are read
   from existing issues, so the board must contain at least one issue.)
5. `create_jira_notification(workspaceId, connection, board, eventIds, filters?, options?)`
   where `board` groups `{ boardId, projectId, statusId, issueNameFilter?,
   passTransitionId?, failTransitionId?, errorTransitionId? }`. `issueNameFilter`
   is a summary word (empty = all issues). A transition id only matters when its
   event is selected. `options` are the report options of Workflow 1:
   `attachPdfReport: true` attaches the bench report as a PDF and
   `attachMarkdownReport: true` as `<report name>.md`, to each issue it comments.

`apiKey` is write-only like every other secret — resend it on
`update_jira_notification`. All four lookup tools contact JIRA (open-world) and
may take a few seconds.

Note: `test_notification` only posts a **dummy comment** on the source-column
issues to confirm wiring — it does **not** transition anything. Issues are
actually moved (via the pass/fail/error transitions) only on a **real test
run's** Passed/Failed/Error event.

## Notes

- The lookup tools and `test_notification` reach an external target (JIRA / the
  configured channel) — the open-world tools in this set. Everything else stays
  within the OctoPerf dataset.
