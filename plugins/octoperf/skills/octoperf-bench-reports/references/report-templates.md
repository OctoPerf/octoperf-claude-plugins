---
name: octoperf-bench-reports/references/report-templates
description: Read when you save a bench report as a report template, apply a template to a report or to a run, or review the workspace templates, and need what a template keeps of a report.
---

# Report templates

A **report template** is a saved report layout — the report items and
settings of a report, with the run they were read from taken out — so
that the next run's report can be given the same shape in one call. It
is a **workspace** entity: every project of the workspace sees the same
list. In the UI: **Analysis → Report Templates**.

| Tool | What it does |
|---|---|
| `list_report_templates(projectId)` | the templates of that project's workspace — id, name, description, `itemCount`, url |
| `get_report_template(projectId, templateId)` | the template in full: its `items` and `configs`, the "Report Contents" of the UI |
| `create_report_template_from_report(reportId, name?, description?)` | saves an existing report as a template; the report is untouched |
| `patch_report_template(projectId, templateId, patch)` | RFC 6902 JSON Patch over the template — its report items, its per-metric colours and Apdex, its settings |
| `apply_report_template(reportId, templateId)` | replaces a report's items with the template's, repointed at that report's run |
| `update_report_template(projectId, templateId, name?, description?)` | renames it |
| `delete_report_template(templateId)` | drops the layout; the reports built from it keep their items |

A template is also what a run's report can be built from in the first
place: `run_scenario(scenarioId, templateId)` and
`schedule_scenario_once` / `_cron` with a `templateId` give the new run
the template's shape instead of the default layout — the Template
picker of the launch page and of the scheduler. That is one call
instead of run-then-apply, and it is the only way for a scheduled job,
which fires with nobody there to apply anything.

**A template is not a copy of the report.** On the way in, filters that
only mean something inside the run the report was built on are
stripped: the load generator that served a request (`injectorId`), the
region it ran from (`region`), and the monitoring connections the run
created for itself (the load generators' own host and JVM
connections). A metric whose filters all disappear is dropped, and a
report item left without a single metric is dropped with it. That is
why `create_report_template_from_report` answers with `sourceItemCount`
and `runSpecificFilterFields` next to the template's own `itemCount` —
say what did not make it in rather than presenting the template as
faithful.

**Applying one replaces the report's items**, and the previous layout
is not recoverable. Only the report's own time range survives; the
template's `${PROJECT_NAME}`, `${REPORT_NAME}`, `${PROJECT_DESCRIPTION}`
and `${REPORT_DESCRIPTION}` placeholders are filled in on the way.
`apply_report_template` refuses on a report that compares several runs:
the mechanism repoints every report item at `benchResultIds[0]`, so a
comparison report would come back with a single column.

**Editing a template.** `patch_report_template` writes the same fields
the Report Templates page edits. Where presentation lives:

- **a metric's colour** — a `SingleColorReportConfig` in *that metric's*
  own `configs`, e.g. `/items/2/metrics/1/configs/-` with
  `{"@type":"SingleColorReportConfig","color":"#CC5500"}`;
- **a metric's Apdex** — an `ApdexReportConfig` in the same place;
- **a metric's Y axis** — an `AxisReportConfig` in the same place, e.g.
  `{"@type":"AxisReportConfig","scale":"LOGARITHMIC","dedicated":true}`.
  `scale` is `LINEAR` or `LOGARITHMIC` (`LINEAR` when absent); `dedicated:
  true` takes the metric off the axis it shares with the metrics of its
  unit and gives it one of its own. The scale belongs to the axis but is
  stored per metric: write the same `scale` on every metric of one axis.
  Only line charts, unstacked bar charts and percentiles charts draw it,
  every other report item ignores it. Two `CUSTOM` curves of different
  `metricName`s sharing a unit need one (see `octoperf-report-item-editing`);
- **a `CUSTOM` metric's unit** — a `UnitReportConfig` in the same place, e.g.
  `{"@type":"UnitReportConfig","unit":"TIME"}`. `unit` is `TIME`
  (milliseconds), `DATA` (bytes) or `DEFAULT` (a plain number); copy it from
  the `metricUnit` tag of the metric (`get_report_tag_values`). Without it a
  `CUSTOM` curve is drawn as a plain number;
- **the template-wide settings** — the root `/configs`.

Two things it will not do. It refuses a patch that changes `id` or
`workspaceId`. And, unlike `patch_bench_report`, it cannot check a
metric against a run's allow-select descriptor — a template has no run
to resolve one from, so an impossible metric surfaces only once the
template is applied. When the change is about *which* metric rather
than how it looks, shape a real report first and re-extract.

**Where templates fit the workflow.** The natural loop is: shape one
report the way the user wants it → save it as a template → give it to
the next runs, either up front (`run_scenario(templateId)`,
`schedule_scenario_*(templateId)`) or after the fact
(`apply_report_template`). `create_report_template_from_report` is the
only way to create one — there is no writing a template from scratch.
