---
name: octoperf-loadrunner-migration/references/unconverted-script
description: Read when the unconverted list reports an UNSUPPORTED_PROTOCOL, SOCKET_PROTOCOL, SAP_PROTOCOL, RDP_PROTOCOL, TERMINAL_PROTOCOL, CUSTOM_C_CODE, UNSUPPORTED_FUNCTION, THINK_TIME_NOT_LITERAL, CONDITION_NOT_SUPPORTED, LOOP_BOUND_NOT_LITERAL, CONTROL_FLOW, MISSING_SNAPSHOT, TRANSPORT_OPTION or CONVERSION_FAILED entry, to rebuild by hand the part of the script the importer could not convert.
---

# Unconverted script

## `UNSUPPORTED_PROTOCOL` — a different script, not a harder one

The `.usr` declares an `ActiveTypes` that is not HTTP. **The rule is a
one-name allowlist**: `QTWeb`, LoadRunner's token for HTTP/HTML, is
converted and every other token is reported here — including one nobody
has seen before, since a token that travelled silently would be a script
converted on a guess. `function` holds whichever it was. The corpus's are
`TruClientWeb`, `TruClient2Web`, `TC4Mobile`, `Web2UI`, `Web2UIMob`,
`DevWeb`, `RTE`, `RDP`, `SapGui`, `General-Java`, `WS_SOAP` and
`SAP_Web`, but do not read that as the list to match against.

**No Virtual User is created for that script.** The importer does not
enumerate its calls either: fifteen TruClient scripts in the corpus
would have contributed 372 `truclient_step` entries, and a report of 372
lines that all say the same thing hides the ones that matter.

There is nothing to translate. A TruClient or Web2UI script drives a
real browser through recorded UI steps; a DevWeb one is JavaScript. The
traffic has to be recorded again against the live application — with
OctoPerf's own recorder, or as a HAR imported through
`import_har_virtual_user`.

An `ActiveTypes` the assessment reports as empty is not this. A script
declaring no protocol is walked and converted on the strength of its
calls, because an absent `ActiveTypes` says nothing about what a script
does. All seven such scripts in the corpus turned out to be UFT or
protobuf with no `web_` call at all — which is what walking them
established.

## `SOCKET_PROTOCOL`, `SAP_PROTOCOL`, `RDP_PROTOCOL`, `TERMINAL_PROTOCOL` — the same, one call at a time

A script that declared a convertible protocol, or none, and then calls
`lrs_*` (WinSock), `sapgui_*`, `rdp_*`, `ctrx_*` (Citrix) or `te_*`
(terminal emulation). That is a mixed script: its HTTP half converts and
this half does not.

`function` names the call and `line` places it. Decide per script
whether the HTTP half is a test on its own. A journey that logs in over
SAP GUI and then browses over HTTP is not — the browsing depends on a
session the converted half cannot open.

## `CUSTOM_C_CODE` — the C is the script, not decoration

A call whose name carries none of LoadRunner's own prefixes. Either the
C library — `sprintf` is 108 call sites in the corpus, beside `malloc`,
`strtok`, `atoi`, `fopen` — or a helper the author wrote:
`wi_start_transaction`, `mystrcat`, `login`, `get_google_access_token`.

494 entries on the corpus, and they are the difference between a
recording and a framework. Read them together rather than one at a
time, and ask what the C was **for**:

- **It computed a value later sent.** `sprintf(url, "%s/item/%d", base,
  i)` feeding a request. Rebuild the value as an OctoPerf variable, or
  as a `JSR223Action` if it needs arithmetic. The request itself will
  already be in the tree, pointing at whatever literal the recording
  held.
- **It wrapped web calls.** `wi_generic_html_get` and its like are the
  author's own request functions. Their bodies are in the script's `.h`
  or in an action the `.usr` does not list, so the importer never saw
  them and no request came out. Find the body, read what it sends, and
  build the request by hand — or re-record the journey, which is usually
  faster.
- **It logged, timed or counted.** `lr_output_message` and its family
  are dropped silently and never appear here. What does appear —
  `lr_user_data_point`, `wi_startPrintingInfo` — is instrumentation, and
  OctoPerf measures its own. Delete the marker.
- **It paused.** `sleep(...)`, 7 sites on the corpus and not one of them
  a plain literal — the arguments are C locals, so there is no duration
  to carry over. A Delay action is the replacement and you choose the
  number. Two things to know before you do: `sleep` takes
  **milliseconds on a Windows load generator and seconds on a Linux
  one**, and the archive never says which the script was written for, so
  a mechanical conversion would be a factor of 1000 decided by a guess.
  And unlike `lr_think_time` it is not think time — `[ThinkTime]
  Options=NOTHINK` does not switch it off, which is usually why the
  author reached for it.

A script whose `unconverted` is all `CUSTOM_C_CODE` and whose tree holds
no request is the framework case of the skill's first step, *Decide before you import*.
Say so rather than patching sixty markers.

## `UNSUPPORTED_FUNCTION` — read the function, most are one line

A real `web_*` or `lr_*` function with no converter yet. 50 distinct
functions across the corpus; these are the ones you will actually meet:

| Function | What it did | What to do |
|---|---|---|
| `lr_user_data_point` | A custom metric | Delete; OctoPerf measures its own |
| `web_js_run` | Ran JavaScript in the page | Not HTTP. Either the value it computed is correlatable, or the journey needs re-recording |
| `lr_get_attrib_string` | Read a command-line attribute | A variable holding what the runtime passed |
| `web_reg_async_attributes`, `web_stop_async` | Long-polling or server push | Neither is request/response. Model the polling with a Loop container, or drop it |
| `web_websocket_connect`, `web_websocket_send` | A WebSocket session | OctoPerf has WebSocket support; rebuild the session by hand |
| `web_stream_open`, `web_stream_play`, `web_stream_close` | Played a media stream | Read `Protocol=` on the open. `HTTP` is a progressive download and rebuilds mechanically: one GET on its `URL`, then a Delay of `PlayingDuration` seconds so the journey keeps its tempo. Close and stop convert to nothing. The GET pulls the whole media at once where the player spread it across the play — same bytes, different rate. Any other protocol is not HTTP; leave it reported |
| `lr_mysql_*`, `lr_xml_get_values` | A database query, XML reading | Not traffic. Usually setup that belongs outside the test |
| `lrvtc_*`, `vtc_*` | LoadRunner's Virtual Table Server | A shared value store. A shared CSV variable is the nearest thing; a counter if it was minting ids |

Anything not in that table: read the function name, look it up if you do
not know it, and ask whether it produced traffic. If it did not, delete
the marker.

## `THINK_TIME_NOT_LITERAL` — the pause is gone, and it was real

`lr_think_time(RThinkTime)`. The duration is a C variable, so there is
no number to convert and none is invented: an invented pause lowers the
throughput the test was written to produce. No Delay is built, and the
entry is here because the silence cuts the other way — the converted
user runs faster than the script did.

`facts` is a `LoadRunnerThinkTimeFacts` holding the duration as the
script wrote it. That text is where to start: find where the variable
was filled — a runtime attribute, a `rand()`, a value read from a file —
and decide what the test was meant to wait for. Then add a Delay with
that number.

**Check `default.cfg` before you do.** `[ThinkTime]` states whether think
time runs at all and by what factor, and both apply to what you add:
`Factor=1.5` on a two second pause is three seconds. A script with
`Options=NOTHINK` never reports this kind — there the configuration
removes every pause, the literal ones included, and adding one back
would be a test the customer never ran.

7 sites on the corpus, against 725 think times that name a number.

## `CONDITION_NOT_SUPPORTED` — the guard is gone, the branch is not

The construct converted and its condition did not. **The steps are in
the tree**: an `if` whose guard could not be read becomes an If
container on `true` with the `else` beside it on `false`, so the branch
the script guarded still fires and the alternative does not. A `while`
gets a blank condition, which ends the loop on its first failing request
rather than never.

A chain of `else if` stacks rather than flattens: each `if` after the
first lands inside the preceding `else`, so it sits under a container on
`false` and cannot fire whatever its own guard says. **Only the first
branch of a chain runs.** Re-expressing one condition is not enough
there — the cascade has to be rebuilt as a whole, and until it is, the
branches below the first are unreachable rather than merely unguarded.
91 `else if` across the corpus, in 10 files.

`facts` is a `LoadRunnerConditionFacts` holding the raw C.

Three C shapes convert, and all three read a LoadRunner parameter:

```c
strcmp(lr_eval_string("{status}"), "OK") == 0
atoi(lr_eval_string("{count}")) >= 1
strstr(lr_eval_string("{body}"), "token") != NULL
```

Everything else reads a C local, and that is why it cannot convert
rather than a gap to be filled. The corpus's four most common
unconverted guards say it plainly:

- `rc != LR_PASS` (48 sites) — `rc` is never set from a `web_*` call.
  It comes from the author's own functions: `wi_end_transaction`,
  `WT3_SignIn`. It means "my helper failed", and nothing on the OctoPerf
  side stands for that.
- `iVerbosity >= 2` (43) — a debug switch, set from a constant or a
  command-line parameter. Decide whether the debug branch should run at
  all; usually it should not, so delete that container.
- `stricmp("X", LPCSTR_RunType) == FOUND` (28) — a run-mode switch on a
  C local read at startup. If the value comes from a parameter, rewrite
  the condition against the variable; if it comes from the command line,
  decide the mode now and delete the branch that does not run.
- `strcmp(Day, "Monday") == 0` — a local filled earlier in the C.

For each entry, decide which branch the test should take, then either
delete the container that must not run, or give the surviving one a real
condition with `patch_virtual_user`. Leaving both at `true`/`false` runs
one path forever, which is a decision by default rather than a bug — but
make it deliberately.

## `LOOP_BOUND_NOT_LITERAL` — decide the count

A `for` whose iteration count is not a literal. The body is in a plain
container that runs **once**, and `function` holds the loop header —
`i = 0; i < iCount; i++`.

Inventing a number would silently change how much load the script
generates, which is why it was not. Read the header, find what bounds
it, and either put the count on a Loop container or accept the single
pass. A loop bounded by a retry counter usually should run once.

52 of the corpus's 83 `for` loops land here, so this is common and
usually cheap.

## `CONTROL_FLOW` — a fall-through to widen

A `switch` case that falls through carrying a body of its own. The case
before it would need its body copied into every case beneath, which the
importer does not do.

Rare: one `switch` in 276 corpus scripts. `function` names the case.
Either copy the body down, or widen the guard of the case below to cover
both labels — the guards are plain expressions on the switch subject and
`patch_virtual_user` can rewrite them.

An empty fall-through — `case 1: case 2:` — is already folded into one
guard and never appears here.

## `MISSING_SNAPSHOT` — the click has no URL to recover

A `web_link` or `web_image` whose `Snapshot=` names a `data/tNN.inf` the
archive does not hold. The step is a named marker rather than a request,
because there is genuinely nothing to fetch.

Almost always a packaging mistake: re-zip the folder **with** its
`data/`. If the snapshots really are gone, find what the click did in
the application and build the request by hand — `function` names the
function and `line` places the call, whose `Text=` or `Src=` says what
was clicked.

## `TRANSPORT_OPTION` — the script configured the handshake

`web_set_sockets_option` sets things about the connection rather than
about a request. Three options across the corpus's 343 call sites, and
seven of every ten ask for what a converted virtual user already does —
so they are not reported at all and you will not see them here.

`facts` is a `LoadRunnerTransportFacts` with the option and its value.
What to do depends entirely on which:

**`SSL_VERSION` set to a version.** The script pins TLS 1.1, 1.2 or
"TLS". A converted virtual user negotiates, which is right far more often
than a pin — a pin usually outlived the reason it was added. Try without
it first. If the target genuinely refuses to negotiate, set
`https.default.protocol` in the user profile's JMeter properties;
`SSL_VERSION=AUTO` is the value that needed nothing and never appears in
a report.

**`TLS_SNI` set to `0`.** The script asks the load generator *not* to
send the server name during the handshake. Java has sent it by default
for years and OctoPerf does not switch it off, so a converted script
sends it. This matters only against a server that presents a different
certificate when it sees a name — check the certificate the target
returns before assuming it is harmless. `TLS_SNI=1` is the other value,
and it needed nothing.

**`INITIAL_AUTH` set to `BASIC`.** The script sends its credentials
without waiting for the challenge. OctoPerf sends a server authorization
the same way, so there is nothing to add for the *timing* — what carries
the credentials is `web_set_user` in the same script, which the import
converts on its own. If that script reports a `SERVER_AUTHORIZATION`,
read its entry in the `unconverted-parameters` reference; if it does not, the
authorization is already on the server and this entry needs nothing beyond checking
that it is.

## `CONVERSION_FAILED` — the importer broke on this one

A converter threw. `facts` is an `ImportFailureFacts` with the
exception, and the call is a named marker in the tree so nothing else
was lost.

A VuGen body is C: a hand-edited argument list, a macro that expanded to
something unexpected. Read the `.c` at `line`, build the request by hand
if it was one, and **report it** — a `CONVERSION_FAILED` is a gap on our
side, not in the script.
