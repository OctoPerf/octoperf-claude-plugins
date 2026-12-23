---
name: octoperf-scenario-diagnosis/references/jmeter-log-signatures
description: Read when a run stopped before its planned duration, or a per-sample network error needs its cause, to match the jmeter.log line or the Java exception that tells why.
---

# jmeter.log signature catalogue

**Log retention.** JMeter / Playwright log files are erased **7 days
after the run**, or as soon as the user leaves the design screen.
Zipped logs >200 MB are dropped entirely. Old runs may have no logs
to read — confirm freshness before promising a re-read.

When the test stopped earlier than its planned duration (or finished with the
"no more users running" pattern), pull `jmeter.log` via
`list_bench_result_files` + `read_bench_result_file_lines` and grep for one of
these signatures to tell *why* it ended:

| Log signature                                                                                | Meaning                                                                                             | What to tell the user                                                                                                          |
|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `Thread finished: <id>` repeated as threads drain before duration ends                       | **End of iterations** — VUs hit their max-iterations policy                                         | Planned stop. Increase iterations or duration if more load was expected.                                                       |
| `End of file:resources/<csv>.csv detected for CSV DataSet:<name> ... stopThread:true`        | **CSV exhausted** — End-of-File policy = Stop VU                                                    | Planned stop. Either grow the CSV file or change EOF policy to Recycle / Continue.                                             |
| `Shutdown Test detected by thread: <id>`                                                     | **On-Sample-Error policy fired** — at least one sample failed and the policy is Stop VU / Stop test | Policy-driven stop. Check the failing samples to decide whether to relax the policy.                                           |
| `<user>@octoperf.com aborted the test` then `Test status changed: RUNNING => ABORTED`        | **Manual abort** by a user in the UI                                                                | Operator action. Nothing to fix on the VU side.                                                                                |
| `WARN Aborting stall test (expected end time:<ts> is past now)`                              | **Stall abort** — batch killed an unresponsive run 20 min past its planned end                      | The test stopped responding to shutdown signals (long loops / scripts / timeouts). Inspect per-action metrics for the culprit. |
| `o.a.j.JMeter: Command: Shutdown received from /127.0.0.1` (and nothing else)                | **Load generator killed** — container shutdown from outside JMeter                                  | Infra event (on-premise agent stopped, container removed, OOM). Re-run on the cloud or a healthier agent.                      |
| `ERROR: java.lang.RuntimeException: Failed to perform cmdline operation: jmeter-plugins.org` | **Plugin download failure** (on-premise agent without internet)                                     | Provide the plugin JAR via the project files menu, or disable plugin download in the on-premise infra settings.                |

Read the tail of `jmeter.log` first (the last 100 lines usually carry the
shutdown signature), then scan from the top if the cause isn't terminal.

**Per-sample network failure signatures** are a different beast — they show
up in the Errors report item / `get_report_errors` (response code = `-1
UNKNOWN`) rather than as test-stopping events. The list is capped, so it does not tell how
often one happens: `count_bench_errors` gives the real count of an action's errors. When the LLM
sees these in the `errorMessage` field of a `BenchError`, the cause is **not** in the VU and is
**not** under OctoPerf's control:

| Java exception in `errorMessage`                                            | Cause                                                       | What to tell the user                                                                              |
|-----------------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `javax.net.ssl.SSLException: Connection reset`                              | TCP connection torn down mid-handshake                      | Target rejected the connection. Most often **DDoS protection / WAF** rate-limiting the LG IPs.     |
| `java.net.SocketTimeoutException: Read timed out`                           | Server accepted but didn't answer within timeout            | Target is overloaded or the action's response timeout is too tight. Check server monitoring first. |
| `javax.net.ssl.SSLHandshakeException: Remote host terminated the handshake` | Server cut the TLS handshake                                | Almost always **WAF / DDoS protection**. Suggest dedicated IPs or whitelist the LG IP ranges.      |
| `org.apache.http.NoHttpResponseException: <host> failed to respond`         | TCP connection alive but server returned no HTTP response   | Server-side request handling failed silently — often a saturated thread pool.                      |
| `org.apache.http.conn.HttpHostConnectException: ... Connection timed out`   | LG couldn't open a TCP connection within timeout            | Network path issue (firewall, routing, target IP unreachable from the LG region).                  |
| `java.net.NoRouteToHostException: No route to host`                         | LG cannot reach the target at all (no route in routing tbl) | Target requires IP whitelisting — suggest the LG region's IP range or a dedicated IP.              |

When two or more of these appear under load but **not** in a smoke run, the
diagnosis is almost always *server-side mitigation kicking in* (rate-limit,
WAF, DDoS-protection) rather than a real capacity issue.
