---
name: octoperf-monitoring/references/apm-integrations
description: Read when a project gets an APM integration, to know which headers W3C Trace Context and the vendor integrations add, which engines send them to which hosts, what tracesPerSecond and domains change, and when sanity_check_scenario warns APM_NOT_PROPAGATED.
---

# APM integrations — what each kind sends

- **W3C Trace Context** (`W3C_TRACE_CONTEXT`) adds `traceparent` and `baggage` to the requests of
  a run, with the keys `octoperf.test`, `octoperf.vu`, `octoperf.transaction` and
  `octoperf.request`. The JMeter, K6 and Playwright Virtual Users send them, on every request;
  Selenium does not. JMeter sends all four; K6 sends `octoperf.transaction` only inside a `group`
  and `octoperf.request` only for a request tagged with a `name`; Playwright sends no
  `octoperf.request`. `tracesPerSecond`, from 1 to 1000, sets the traced requests per second of the
  whole test on average, each request of a Virtual User having the same chance, about
  `tracesPerSecond` × 3600 an hour (10 when omitted at creation). With a live-load
  margin, the rate is reached only when the load is raised to the top of the margin. A high value
  raises the APM's bill and may exceed its ingestion quota, which then drops traces, and the traced
  application spends CPU exporting the spans, which skews the response times measured: keep the
  default unless the user asks for more. On Chromium, `domains` lists the extra hosts that receive
  the headers in Playwright, besides the host the test first navigates to; a navigation, a redirect
  or a popup to any other host gets none. Firefox and WebKit send them to every host, as JMeter
  does, so `domains` has no effect there; they carry one trace per iteration and replace a
  `traceparent` the application sets itself. Chromium and K6 keep a `traceparent` or a `baggage` the
  application or the script sets; Chromium leaves out the requests of out-of-process iframes and of
  workers. JMeter replaces the `traceparent`, `tracestate` and `baggage` recorded in a Virtual User,
  and gives each embedded resource and each redirect a `traceparent` of its own.
- **Vendor integrations** (`DYNATRACE`, `APP_DYNAMICS`, `INSTANA`) add that vendor's headers to
  the JMeter Virtual Users only. They may run beside W3C Trace Context, which JMeter, K6 and
  Playwright send and Dynatrace, AppDynamics and Instana read: once W3C is on, advise switching the
  vendor integrations off, unless dashboards or request attributes still read their headers.
- A user profile whose engine does not send the headers of one of the project's integrations
  gets an `APM_NOT_PROPAGATED` WARNING from `sanity_check_scenario`, except a vendor's on a K6 or
  Playwright profile once W3C Trace Context is on, since W3C traces it. It never blocks the launch.
