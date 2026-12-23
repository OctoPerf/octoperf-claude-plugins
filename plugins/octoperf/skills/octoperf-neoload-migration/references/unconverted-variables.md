---
name: octoperf-neoload-migration/references/unconverted-variables
description: Read when the unconverted list reports a GENERATED_VARIABLE, PREDEFINED_VARIABLE, ENCRYPTED_VARIABLE, SERVER_CREDENTIALS, SERIALIZED_VARIABLE, CORRELATION_CANDIDATE or COLUMN_MAPPING entry, to give the variable its value, its source or its correlation rule.
---

# Unconverted variables

## `ENCRYPTED_VARIABLE` — type the password back in

NeoLoad encrypts password variables with a key held by its own
installation, so the value cannot travel. The variable does: it is
already in the project as an **empty secret variable** under its
original name, so every `${…}` reference still resolves. Ask the user
for the value and set it with `create_secret_variable`. Nothing else
needs touching — leave the name alone, the project points at it.

No facts: the `marker` is the variable name, and that is all there is.

## `SERVER_CREDENTIALS` — type the password back in, on the server

A NeoLoad server that authenticates. Both sides hang credentials off the
server, so the scheme and the user came over onto the OctoPerf HTTP
server; the password did not, being encrypted with NeoLoad's own key.

The `marker` is the user name; `facts` names the `server`, the `scheme`
and the `user`. Ask for the password and set it on the server — this is
not a variable, so `create_secret_variable` is the wrong tool: patch the
server's authorization instead. Until then every request to that host replays
unauthenticated and fails as a 401, which is worth knowing before you
read that as a correlation problem.

A scheme other than Basic is reported the same way but carried no
further: nothing was attached, so the authentication has to be rebuilt
whole.

## `GENERATED_VARIABLE` — rebuild it where it is used

A value NeoLoad recomputed as the test ran, with no OctoPerf variable
able to hold it. Three shapes of facts land under this one kind, so read
`@type` first:

- **`NeoLoadGeneratedVariableFacts`** — a random string, a random UUID, a
  date. `source` says which, and `function` **is the JMeter function that
  replaces it**, already written: take it from there rather than looking
  one up in the table below. `script` carries the source when NeoLoad
  computed the value with JavaScript, which is then rewritten as a
  `JSR223Action` the way the reported scripts are.
- **`NeoLoadSqlFacts`** — NeoLoad filled it from a database. `database`
  is the address it read from and `query` the statement. The archive
  carries neither the rows nor the password: export the rows once and
  upload them as a CSV variable, or query at run time with a JDBC sampler
  if they have to be fresh. An empty `database` means the project named
  no connection — ask where the rows came from.
- **`NeoLoadQueueFacts`** — values passed between Virtual Users through a
  queue holding `size` entries and waiting `pollTimeoutMs` for one.
  OctoPerf has the same queue, shared across every load generator: add a
  `PollQueueAction` on queue `name` before each place that read
  `${name}`, and a `PutQueueAction` wherever the test fed it. Poll into a
  variable of that same name and the references already written keep
  working. Do not reach for a CSV variable, which hands rows out but
  never takes any back.

For the first shape, put the replacement **in the request that uses the
value**, not in a project variable: a project variable is a JMeter User
Defined Variable, evaluated once when the thread starts, which would
freeze a timestamp NeoLoad refreshed on every iteration. Inline in the
request, these are evaluated per sample — and are what `function`
already holds:

| NeoLoad drew | Function |
|---|---|
| a random string | `${__RandomString(10,abcdefghijklmnopqrstuvwxyz)}` |
| a random UUID | `${__UUID()}` |
| a random UUID, upper case | `${__changeCase(${__UUID()},UPPER,)}` |
| the current date | `${__time(dd/MM/yyyy,)}` |
| a date walking forward | `${__timeShift(...)}` |

OctoPerf's own random variable is numeric, which is why none of these
convert to one — do not try to substitute it.

## `PREDEFINED_VARIABLE` — the name resolves to nothing, decide what it meant

NeoLoad defines thirteen variables itself, all named `NL-…`, plus a
`${<loop>_counter}` inside every loop. Nothing in the project declares
them, so nothing was created for them here — and an unresolved `${…}`
travels as its own text: a switch on one matches no case, a path built
from one is requested verbatim, and neither fails.

Two are rewritten before you see them and are never reported:

| NeoLoad | becomes |
|---|---|
| `${NL-VirtualUserId}` | `${__threadNum}` |
| `${<loop>_counter}` | `${__intSum(${__jm__<loop>__idx},1)}` |

The second is the loop's iteration number. JMeter publishes the same
index for a Loop, While or ForEach controller under
`__jm__<controller name>__idx` and counts it from zero where NeoLoad
counts from one, hence the sum. It is rewritten only for the loops the
project declares: a counter variable of your own called
`something_counter` is a variable like any other.

An entry here is one of the rest. `facts.reference` is the name without
its `${…}` — search the tree for it, the reference is still there —
and `facts.closest` is the expression that says the same thing where one
does:

| `reference` | what it held | `closest` |
|---|---|---|
| `NL-UserPathName` | name of the User Path | `${__threadGroupName}` — check what the run calls the population |
| `NL-HttpRequestName`, `NL-HttpRequestPageName`, `NL-HttpRequestTransactionName` | the request, page or transaction being played | `${__samplerName}`, which only resolves inside the sampler's own children |
| `NL-HttpRequestId`, `NL-TestResultId`, `NL-ScenarioName`, `NL-ProjectName`, `NL-ZoneName`, `NL-ControllerIp`, `NL-CustomResources`, `NL-TestStatus` | the run, not the traffic | nothing: a JMeter script is told none of them |
| `<name>_counter` naming no loop | the iteration counter of a container | nothing published: the closest is JMeter's own thread iteration, `${__groovy(vars.getIteration())}` — check its base against your first pass |

Where `closest` is empty, ask what the value was for before rebuilding
it. Half of them are only ever used to label something — a header, a
logged line, a filename — and a constant variable holding your own
label is a truer answer than a function reaching for a name JMeter does
not have.

## `SERIALIZED_VARIABLE` — re-enter the values

NeoLoad stores list variable rows as a Java-serialized blob, which the
importer refuses to deserialize — reading an arbitrary object graph out
of an upload is how a file import becomes remote code execution.
`facts.columns` carries the column names, which is the shape to re-enter.
Ask the user for the values, or pull them from the running NeoLoad
project, then create a CSV variable with `create_csv_variable`.

## `CORRELATION_CANDIDATE` — the rule the project asks for and never states

The only entry that reports nothing broken. NeoLoad extracted a value from
a response and then left the recorded copy of that same value in clear on
other requests — its own correlation injected the variable in some places
and not others. Those requests replay a value from the recording session.

Nothing is created for it on purpose: a rule rewrites every match in every
Virtual User of the project, which is a decision about the test rather than
a translation.

The facts are read, not guessed. `expression` is NeoLoad's own, which is
known to capture the value; `extractFrom` is where it was found to match
when the expression was run against the recording; `occurrences` counts the
requests still carrying the literal and `targets` names the parts of them
it sits in, in the words `create_correlation_rule` takes.

```json
{"@type": "NeoLoadCorrelationFacts",
 "variable": "SAP_JSESSIONID", "expression": "(?i:set-cookie): JSESSIONID=([^;]+)",
 "extractFrom": "HEADERS", "targets": ["HEADER", "PATH"],
 "occurrences": 4, "virtualUsers": ["OctoPet"]}
```

Create it with `create_correlation_rule` under `variable` — reusing the
`expression` and `extractFrom` as they come — then `apply_correlations_to_virtual_user`
on each Virtual User `virtualUsers` names, and poll the task. The engine
plants the extractor on the request whose recorded response holds the value
and rewrites the literal wherever it sits, so nothing has to be patched by
hand.

A value under six characters is never proposed, dynamic or not: a category
name of four characters occurs across a tree for reasons that have nothing
to do with a session, and a rule rewriting all of them breaks more than it
fixes.

**And the list is precise rather than complete.** It reports what NeoLoad
itself correlated; a value NeoLoad never correlated is invisible to it and
stays hard-coded — the `_sourcePage` and `__fp` tokens of a Stripes
application are the usual example. Those surface at validation, which is
where `octoperf-auto-correlation` takes over.

## `COLUMN_MAPPING` — a parameterisation put back on its own column

The second entry that reports nothing broken, and the only one reporting a
value the import changed rather than carried.

NeoLoad parameterises a recorded request by matching the recorded **values**
against the columns of the data file, so two parameters holding the same
recorded string both resolve to whichever column matched first. A demo
account whose login and password are the same — `demo` / `demo` — signs
in with its login twice:

```xml
<parameter name="username" recordRawValue="demo"              value="${Accounts.username}"/>
<parameter name="password" recordRawValue="${AutoPassword_1}" value="${Accounts.username}"/>
```

Nothing in the project says the second one is wrong, and it imports clean:
the tree looks right, the request answers 200, and the session is simply
never signed in. What says it is the pair — two parameters of one request
reading the same column, one of them named after another column the same
variable declares — so the reference is moved onto the column carrying the
parameter's name and the move is reported here.

```json
{"@type": "NeoLoadColumnMappingFacts",
 "parameter": "password", "variable": "Accounts",
 "stated": "username", "used": "password"}
```

`stated` is the column the NeoLoad project points at, `used` the one the
import bound instead, and `marker` names the request itself rather than a
planted action — nothing was planted, the parameter converted. Nothing to
do in the normal case — check it and move on. Two things are worth a look:

- **Fix the source too** if the project stays in use on both sides. The
  Controller replays the same broken sign-in.
- **Put it back** if `stated` was deliberate — a `password` field the
  application really expects the login in. Patch the request's parameter
  to `${username}`, the reference having been rewritten to the column
  name alone by then.

A parameter reading a column of another name **on its own** is never
touched: feeding a search field from a `keyword` column is what
parameterising a request is, and a lone reference carries nothing to tell
that from a mistake. So this catches the collision and not the single
parameter NeoLoad mapped wrong with nothing beside it — if a login works
nowhere and the credentials are the suspect, compare each parameter's
`recordRawValue` against the column its `value` names.
