---
name: octoperf-validation-triage/references/engine-level-failures
description: Read when every entry of the validation index reads a total of zero yet the run failed or aborted, to read the engine logs, then reproduce the run locally before you patch the Virtual User.
---

# 5. Engine-level failure (no index, no HTTP entities)

If `get_virtual_user_validation_index` reads `total: 0` on every entry
but the run is still marked failed/aborted, the validation engine itself
crashed (JMeter OOM, missing Playwright dependency, bad locale, …) — there
are no HTTP samples to read. (The index lists every action of the tree,
even one no run reached: a VU that ran and passed shows
`successTimestamps`, so zero runs everywhere points at the engine, not a
clean pass.) The validation run produces a `benchResultId`
(returned by `validate_virtual_user`) which backs the same log storage
as a real bench run, so:

```
mcp__octoperf__list_bench_result_files(benchResultId)
mcp__octoperf__read_bench_result_file_lines(benchResultId, "jmeter.log")
```

surfaces the engine logs (and any Playwright trace / screenshot / HAR
the engine left behind). Read the tail of `jmeter.log` first — startup
errors are usually within the first 50 lines and fatal errors within
the last 50.

**K6 is the exception.** A K6 script that doesn't compile, or whose init
context throws, reports itself: the index lists one failing entry, at the
action owning the file the error names and at the entrypoint action when it
names none, and its `VALIDATION_RESPONSE` body carries the
positioned message (`main.js:2:11 Unexpected token ;`) against a status
of `Unknown Status`. Both `fetch_validation_http_body` and
`get_validation_failure_detail` read it — the latter returns the validation
pair with no recorded baseline, since a K6 script never had one. An exception
thrown while the script runs (a `TypeError`, a failed `open()`, a `throw`)
reports itself as a bench error carrying `file:line:column` and the stack
trace, read from `k6.log` rather than from the index. So an empty
index for a K6 Virtual User still points at the container (`k6.log`), not at
the script.

**Log retention.** Validation log files are erased **7 days after the
run**, or as soon as the user leaves the design screen. Old validation
runs may no longer have logs — call out the freshness window before
promising a re-read.

For **binary artefacts** (Playwright `trace.zip`, screenshots `.png`,
HAR archives) the line-based reader returns garbage. Use the
binary-aware tool instead:

```
mcp__octoperf__download_bench_result_file(benchResultId, filename)
# returns { url, method: "GET", expiresAt, instructions }
```

GET `url` directly with your code interpreter (single-use token,
valid ~5 minutes) and inspect the bytes locally (e.g. `unzip -p
trace.zip trace.trace`). This is especially valuable for Playwright
VU failures — the JMeter wrapper log only sees the spawn, the actual
selector miss / timeout / navigation abort lives in the trace.

# 5b. Reproduce it locally

A local run answers in seconds where a validation run takes minutes, and
shows the whole engine output at once. `export_virtual_user` returns the
Virtual User in its original format, as a ZIP that runs as is:

```
mcp__octoperf__export_virtual_user(virtualUserId)        # keepOctoperfSpecific=false for a plain JMeter
# returns { url, method: "GET", expiresAt, instructions } — GET once, unzip
```

- **JMeter**: `jmeter -n -t <name>.jmx -l result.jtl -JNAME=value` runs one
  iteration of one user. Every file of the project is in `resources/`, as
  on a load generator, the constants in the Test Plan; a secret is never exported, the plan reads it from the property of
  its name — pass each one with `-JNAME=value`.
- **Playwright**: `npm install`, `npx playwright install chromium` once,
  then `npx playwright test --trace on` for a trace of every step.
- **K6**: `k6 run -e NAME=value <entrypoint>.js`; constants and secrets come
  from `-e`, `row()` reads the whole CSV.

The local run reaches the target from the agent's machine, not from a load
generator: a failure that only happens on OctoPerf (an IP allow-list, a DNS
only the load generator resolves, a proxy) does not reproduce here, and
says so. Apply the fix to the Virtual User, never only to the local copy:
`patch_virtual_user`, then re-validate (step 4, *Apply ONE fix, then re-validate*, of the
validation-triage skill).
