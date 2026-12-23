---
name: octoperf-loadrunner-migration/references/unconverted-parameters
description: Read when the unconverted list reports a PARAMETERISED_SERVER, RECORDED_COOKIE, PARAMETER_TYPE, SAVED_PARAMETER, STEP_NAME_PARAMETER, DATE_PARAMETER, SERVER_AUTHORIZATION or MISSING_DATA_FILE entry, to give the parameter its value, its data file, its server or its cookie.
---

# Unconverted parameters

## `PARAMETERISED_SERVER` — one server edit fixes the whole script

The server a request points at was written with parameters, and not all
of them survived. `facts` is a `LoadRunnerServerFacts` with the recorded
`url` and the `scheme` and `port` the import had to fill in.

Two causes, both common:

- **The whole origin was one parameter.** `"URL={URL_BASE}/actions/Catalog.action"`
  — 602 of the corpus's 5013 recorded URLs. There is no scheme or host
  to read, so the origin was recovered from what the parameter replaced:
  VuGen keeps `OriginalValue`, the literal the parameter stood in for.
  The request now points at the environment the script was **recorded
  against**, where the script pointed at whichever one it was given.
- **The scheme or the port was its own parameter.**
  `"URL={SCHEME}://{HOST}:{PORT}/catalog"` — five sites. A parameterised
  *host* converts faithfully, because a server hostname is substituted
  at replay; a scheme and a port cannot, since an OctoPerf server holds
  one of two protocols and a number.

Either way the fix is one edit, not one per request. Find the server
with `list_http_servers_by_project`, point it at the environment under
test with `update_http_server`, and every request on it follows. Check
`scheme` in the facts against what you expect — HTTPS is the guess, and
a plain-text service will refuse it.

## `RECORDED_COOKIE` — add back the one the application needs

`web_add_cookie` is the third most frequent call of the corpus — 1489
sites — and what it carries is a browser's jar as it stood on the day of
the recording. `function` holds the cookie's name.

None of them is replayed, and that is deliberate. The corpus's cookies
are `userCart` holding a JSON document beside `_ga`, `_gid`,
`AMCV_…@AdobeOrg` and an `mbox=session#…` stamped 2021. Handing every
virtual user of a five-hundred-user test the same analytics identity and
the same expired session is not the load the test claims to produce, so
the virtual user starts with the empty jar OctoPerf gives a new visitor.

One exception, already handled: a cookie whose **value** carries a
parameter — `web_add_cookie("JSESSIONID={jsessionid}")` — is a value the
script correlated out of a response, so it is state the script computes
rather than state it remembers, and it is sent. Those do not appear
here. A parameterised `DOMAIN` does not count: that says where the
cookie applies, not that its value was correlated.

So: for each name, decide whether the application needs it.

- **A session cookie the server sets itself** — `JSESSIONID`,
  `ASP.NET_SessionId`, `PHPSESSID` — needs nothing. OctoPerf's cookie
  manager receives it from the response and stores it, which is what a
  real browser does.
- **A consent, locale or feature flag** — `cookieConsent`, `lang`,
  `ab_variant` — needs adding back, as a `Cookie` header on the first
  request. Take the value from the entry's line in the `.c`.
- **Third-party analytics** — `_ga`, `_gid`, `_gat`, `mbox`, `ak_bmsc` —
  leave out. Replaying an Akamai bot-management token from 500 users is
  worse than not sending it.

`web_cleanup_cookies` is in neither the list nor the tree, and that is
correct rather than a gap: JMeter manages its own cookie store and a
virtual user starts each iteration with an empty jar. A script that
called it deliberately already has what it asked for.

## `MISSING_DATA_FILE` — upload it

A `.dat` a `.prm` names, which the archive did not carry or the storage
would not take. `facts` is an `ImportFileFacts` with the filename.

The CSV variable was created either way, so every reference to it
resolves the moment the file exists. Upload it with
`upload_project_file` under **exactly** that name.

Two of the corpus's 314 tables name an absolute Windows path in
`TableLocation` — a shared table living outside the script folder. Those
were never in the archive and never will be; get the file from whoever
ran the test.

## `PARAMETER_TYPE` — the parameter has nothing to become

A `.prm` parameter with no OctoPerf variable to map onto. `function`
holds its name. Four types and one function reach here:

| Type | What to do |
|---|---|
| `Time`, `Date` | A `JSR223Action` writing the format you need, or a constant if the test does not care |
| `Userid` | JMeter's own thread number. A `JSR223Action` doing `vars.put("id", ctx.getThreadNum())` |
| `Group` | The user profile's name. Usually a constant per profile |
| `Output` | A parameter a LoadRunner function filled in. Find which, and correlate it |

A `SaveCount` on a `web_reg_find` also lands here: the check converted,
but OctoPerf states whether a pattern matched and not how many times.
If the count mattered, a regexp extractor with match number `-1` puts
the count in `${name_matchNr}`.

A `Custom` parameter appears here only when it held nothing. One with a
value became a constant variable, which is what makes the
`{SCHEME}`/`{URL}`/`{PORT}` scripts work.

## `SAVED_PARAMETER` — the parameter is there, the value is not

`lr_save_string` writes a value into a LoadRunner parameter, and it is
the most used function of the reference corpus — 319 sites.
`lr_param_sprintf` writes one too, out of a printf format and its
arguments. Most of them now convert on their own: a parameter written
once with a value the script holds becomes a **constant variable**, and
every reference to it was already being rewritten, so nothing is left to
do. This entry is the rest.

`facts` is a `LoadRunnerSaveFacts` with the parameter name and **every
value the script writes to it**. That list is the whole of what you need,
and its being empty is itself information.

Three cases, told apart by that list.

**Several values.** The script assigns the parameter at different points
— the commonest shape is a transaction name set before each step, one
corpus script writing twenty-one different values into `pTransName`. A
constant standing for one of the twenty-one would run and look right,
which is why there is none.

Set it where the script sets it, with a JSR223 **pre-processor** on the
request that reads it:

```groovy
vars.put("pTransName", "WT3_T07_SignIn")
```

`vars` is the virtual user's own variables, so each user gets its own
value — which is what a LoadRunner parameter is. Do **not** reach for
`props`: those are global to the whole test, and one user's assignment
would land on all of them. The
[JSR223 samples](https://api.octoperf.com/doc/design/edit-virtual-user/action-types/jsr223-actions/jsr223-samples/)
page has the shapes for reading, incrementing and replacing a variable.
Before writing a JSR223 script from scratch, `list_snippets` (with
`language` `GROOVY`) and `get_snippet` give ready-made Groovy, built-in or
shared by the workspace: replace its `${1:default}` tab stops with their
value before writing it into the virtual user.

Two things to watch. A value carrying a quote or a backslash needs
escaping for Groovy — the corpus holds literals with embedded `\"` — and
a JSR223 node per assignment is a node a reader has to scroll past, so if
the same value is set twenty-one times in a row, ask whether the
parameter was doing any work at all.

**One value, and it is empty.** The value came from somewhere the import
does not follow: a C local, a `sprintf` buffer, a database cell read by
`lrd_*`. 86 of the corpus sites are these. The value is genuinely not in
the script, so read the surrounding C — the `CUSTOM_C_CODE` entry in the
`unconverted-script` reference for the same lines usually explains it — and
decide what the parameter should hold.

**A format the import cannot fill.** A `lr_param_sprintf` whose value is
in the script converts like any other write — `"%s %s"` over two
`lr_eval_string` arguments is the text between the conversions with the
parameters in place. Two shapes land here instead. A **numeric
conversion** (`%d`, `%02d`, `%.02x`) formats something the script
computes at replay: a counter, a digest byte, a `time(0)`. And a format
**reading the parameter it writes** — `lr_param_sprintf("Login", "%s%s",
lr_eval_string("{Login}"), …)` — is the script appending to itself, which
no constant can do. For the second, a JSR223 pre-processor reading the
old value and putting the new one back is the faithful answer:

```groovy
vars.put("Login", vars.get("Login") + vars.get("RandomLetter"))
```

One shape lands here and reads oddly: a name `lr_save_datetime` stamps
with **several different formats**, as one corpus script does with
`Today` — `%A`, then `%B %d %Y`, then `%j`. It is reported as a
reassignment rather than as a date because that is what it is: the
parameter holds a different string at different points. Read the formats
out of the script and treat each point separately, using
`DATE_PARAMETER`'s table of what a strftime format becomes.

**A name the `.prm` already declares.** Left to the `.prm` on purpose:
its declaration may read a data file of a thousand rows, and replacing
that with the one value a save happens to write would drop the file
without saying so. Decide which the test meant. If the save was
overriding the file for one journey, a JSR223 assignment on that journey
is the faithful answer; if the file is dead, delete the variable and keep
the constant.

## `STEP_NAME_PARAMETER` — every transaction has the same name

`lr_start_transaction(lr_eval_string("{pTransName}"))` names its
transaction through a parameter. A container's name is fixed when the
test is built, not when it runs, so **no run-time mechanism can rename
it** — a JSR223 assignment will not help here, and neither will
anything else. Every transaction converted from that call carries the
same name, and a report adds up business steps that have nothing to do
with each other.

12 of the corpus's 1880 transaction sites. One resolved by itself: a
parameter written with a single value everywhere became that value. The
rest kept the parameter's name, which at least reads as what it is, and
`facts` carries the values the script writes.

Rename the containers from that list. Order matters and the list is in
the order the script writes them, which is usually the order of the
journey — but check against the requests inside each container before
committing, because 10 of those 12 write the parameter in one file and
open the transaction in another, and the sequence is the caller's.

If the list is empty, the names are not in the script at all. Read the
requests in each container and name it after what it does; a transaction
called `pTransName` in a report is worse than one called
`Search flights`.

## `DATE_PARAMETER` — the date converted, read what it became

`lr_save_datetime` fills a parameter with a formatted date, and most of them
convert on their own: strftime and a Java date pattern name the same
fields, and "now" is a JMeter function. `"%Y-%m-%d"` with `DATE_NOW`
becomes a constant variable holding `${__time(yyyy-MM-dd,)}`, and
`DATE_NOW + ONE_DAY` becomes `${__timeShift(MMMM dd yyyy,,P1D,,)}`. 16 of
the corpus's 44 calls cross over with nothing left to do and produce no
entry at all.

This is the rest, and `facts` — a `LoadRunnerDateFacts` — tells the three
cases apart by which of its fields are filled.

**`expression` filled, and the format holds a time of day.** It did
convert; the entry is here because the two tools compute it at different
moments. VuGen worked the value out at each call, so a script stamping
`"%H:%M:%S"` inside its Action got a fresh clock on every iteration.
OctoPerf's constant variable is a JMeter *user-defined variable*: the
function in it is evaluated once per virtual user, so iteration 2 reuses
iteration 1's time.

Whether that matters is a question about the test, not about the
conversion. If the stamp was decoration — a display field, a log line —
leave it. If the target keys on it, or rejects a replayed timestamp, move
it to a JSR223 **pre-processor** on the request that reads it:

```groovy
vars.put("sTime", new java.text.SimpleDateFormat("HH:mm:ss").format(new Date()))
```

The [JSR223 samples](https://api.octoperf.com/doc/design/edit-virtual-user/action-types/jsr223-actions/jsr223-samples/)
page has the shapes. A date — `%Y-%m-%d`, `%A`, `%B %d %Y` — never needs
this: it is the same all run.

**`pattern` filled and `expression` empty.** The format translated and the
offset did not: the script works it out at replay, as in
`DATE_NOW + ONE_DAY * atoi(lr_eval_string("{p_DaysFuture}"))`. 14 of the
corpus's calls are these, and they are the interesting ones — a date N
days out where N is itself a parameter. That is expressible:

```
${__timeShift(yyyy-MM-dd,,P${p_DaysFuture}D,,)}
```

Read the C to find what the offset really is, then write the shift. Watch
for two parameters added together — `__timeShift` takes one duration, so a
sum needs a JSR223 or a single variable holding the total.

**Both empty.** The format holds a token no date pattern states. `%X` is
the locale's own idea of a time and `%c` its idea of a whole date — there
is no pattern that means "whatever this machine calls a time". Decide what
the target actually expects and write a fixed pattern for it.

## `SERVER_AUTHORIZATION` — the credentials are on the server, minus one piece

`web_set_user("user", password, "host:port")` becomes an **authorization
on the HTTP server** rather than an action, because in OctoPerf
credentials belong to the server and not to a request. The import builds
it and reports what it could not finish.

`facts` is a `LoadRunnerAuthorizationFacts` with the `username`, the
`domain` (empty unless the script wrote `domain\user`, which is the NTLM
form and imports as an NTLM authorization), the `target` exactly as the
call wrote it, and the `server` the import resolved — **empty when it
could not resolve one**. Two things send an entry here, and the `server`
field tells you which:

**A password the script masked.** `lr_unmask("60907177e7c411aa6aea54")`
is VuGen's own obfuscation, not an encoding, and the value cannot be read
back outside LoadRunner — 16 of the corpus's 17 `web_set_user` calls use
it. The server, the username and the domain are all in clear and are
already set; only the password is empty. Ask whoever owns the test for
it, then type it into the authorization on the server named in `server`.
Put it in a **secret variable** if the project has one and reference it,
rather than in clear on the server.

**A target the script parameterised.** `"{URL}"` or
`"{host_nimbusserver_aos_com_8002}"` names a host through a parameter,
so no server could be built and `server` is empty — the authorization
was not created at all. Resolve the parameter to the host it stands for
(the `.prm` file, or the `PARAMETERISED_SERVER` entries for the same
script), find or create that HTTP server, and add the authorization to
it by hand with the username and domain from `facts`.
