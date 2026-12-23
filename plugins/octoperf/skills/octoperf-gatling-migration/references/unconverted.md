---
name: octoperf-gatling-migration/references/unconverted
description: Read when the unconverted list reports one of OPEN_MODEL_INJECTION, THROTTLING, SEQUENTIAL_SCENARIOS, ASSERTION, RENDEZ_VOUS, TRY_MAX, HTML_RESOURCES, XPATH_CHECK, SSE, NON_HTTP_PROTOCOL, JDBC_DRIVER, GRPC_WITHOUT_PROTO, CUSTOM_CODE or EXTERNAL_DEPENDENCY, to decide by hand what the Gatling construct becomes in K6.
---

# 4. Work the `unconverted` list

Every entry names a source and a line. Read the line in the project before acting: the `excerpt` is the line, not
the construct around it.

## `OPEN_MODEL_INJECTION` — decide the model before the numbers

An open injection step. The `load-profile` reference is the whole answer: a scenario that loops
converts to a number of users, one that ends
converts by Little's law, with a measured journey duration, stated to the user as an approximation.

## `THROTTLING` — a ceiling, not a target

`throttle(reachRps(100).in(10), holdFor(1.minute))` targets a throughput. K6 on OctoPerf has no target, but the K6
profile has a ceiling: the `rps` setting of the profile's K6 engine (`octoperf://skills/scenario-composition`),
applied **per injector**. Divide the Gatling figure by the number of injectors, and say that a ceiling slows the
virtual users down rather than adding any.

## `SEQUENTIAL_SCENARIOS` — `andThen`

One scenario starts when another ends. Give the later one a `startTime` equal to the duration of the earlier: K6
starts it then, and `create_scenario_from_k6_options` turns it into the profile's delay.

## `ASSERTION` — thresholds, or an SLA

`assertions(global().responseTime().percentile3().lt(800), global().failedRequests().percent().lt(1.0))` judges the
whole run. Two places can hold it: K6 `thresholds` in the script's `options` — kept at run time, and shown in the
report — `{ http_req_duration: ['p(95)<800'], http_req_failed: ['rate<0.01'] }` — `successfulRequests().percent().gt(95.0)` is
`http_req_failed: ['rate<0.05']`, `responseTime().max().lt(2000)` and `mean()` are `'max<2000'` and `'avg<…'`; or an OctoPerf SLA profile
(`octoperf://skills/sla`) when the user wants it on the report and in trends. `forAll` judges each request on its own
where `global` judges them together: a threshold per request name — `'http_req_duration{name:get user}': ['p(95)<1000']`
— or the global one as an approximation, said as such. Gatling's `percentile3` is the
configured third percentile, 95 by default — check `gatling.conf` before writing `p(95)`.

## `RENDEZ_VOUS` — no barrier in K6

K6 virtual users never wait for each other. Leave it out and say so; if the synchronised burst was the point of the
test, a step in the load (the `load-profile` reference) is the nearest
equivalent.

## `TRY_MAX` — a retry loop

`tryMax(3) { … }` repeats a block until it passes. Write the loop: run the block, stop on success, give up after
three tries. Keep the attempts inside the iteration.

## `HTML_RESOURCES` — K6 fetches no embedded resource

`inferHtmlResources` and `resources(…)` fetch a page's images, scripts and styles. K6 fetches nothing it is not told
to. Either leave them out — say that the page weights and the CDN are then out of the test — or list the resources
the recording shows and fetch them with `http.batch` after the page. On a protocol serving an API — JSON, GraphQL —
`inferHtmlResources` fetches nothing, often left over from a recorder template: drop it, nothing is lost. The same
holds for `inferHtmlResources(BlackList(".*\.js.*", ".*\.css.*", …), WhiteList())` excluding every static type: what
is left are frames, rarely there.

`resources(…)` listing requests of the application itself — the API calls a single-page front end fires together
when a screen opens — is no static content: never drop it. Send the request and its resources in one
`http.batch([main, ...resources])`, which runs them in parallel as Gatling does; a value one of them extracts is
there for the next step, not for its siblings.

## `XPATH_CHECK` — no XPath in K6

Rewrite the check against the text: `parseHTML(res.body).find(…)` when the document is HTML, a regular expression
over `res.body` for a SOAP envelope. Keep the same thing checked, not the same expression.

## `SSE` — not in the binary yet

Server-sent events need an extension the OctoPerf binary does not carry (OctoPerf/octoperf#3466). Leave the stream
out and say it.

## `NON_HTTP_PROTOCOL` — JMS, MQTT, AMQP

No extension of the K6 binary speaks these. The requests around them convert; the messages do not. Report the count
per protocol and let the user decide whether a test without them still answers their question.

## `JDBC_DRIVER` — the database is not Postgres or MySQL, or nothing says which

The K6 binary carries the Postgres and MySQL drivers of `k6/x/sql`. The entry means the call names another database,
or passes its URL through a variable the scan cannot read — `AppConfig.DB_URL`. Find the URL in the project's
configuration: Postgres or MySQL, it converts; anything else, the feeder has to become a CSV exported once from that
database.

## `GRPC_WITHOUT_PROTO` — K6 needs the service description

The upload carries no `.proto`. K6 can still call the service if the server answers **reflection**
(`client.connect(addr, { reflect: true })`) — ask the user, or ask for the `.proto` files and upload them beside the
script.

## `CUSTOM_CODE` — the Java, Scala or Kotlin the simulation runs itself

A function over the session (`exec(session -> …)`, `pause(session -> …)`, `doIf(session -> …)`), a method reference
handed to `exec`, a feeder generated in code, an Expression given as a function — `StringBody(s -> …)`,
`.post(s -> base + s.getString("id"))` — which is the JavaScript expression building that value in the iteration. Read it and rewrite it in JavaScript — most are a few lines: a counter,
a date, a value computed from another. What it reads from the session is a variable of the iteration, or a
module-scope variable if it outlives it.

A field of the simulation that the functions write — `private var bearerToken`, a token cached for five minutes
— is shared by every Gatling user of the JVM. K6 virtual users share no memory: keep it at module scope, one copy
per VU (each VU then fetches its own token), or compute it once in `setup()` and hand it to every VU when it never
has to change during the run. Say which, since the number of calls to that endpoint changes.

Credentials written in the sources — a client secret, a password in an `object Configuration` — go to secret
variables. Ask the user for the values of the target rather than copying those of the repository.

The session is immutable: a function changes it only through the session it **returns**. Read the return, not every
`set` — in `exec { it.set("total", "#{total}"); it.set("page", 1) }` the first `set` is thrown away and `total` keeps
what `saveAs` stored; rewriting both as assignments changes what the script does. A `repeat { … }` or `doIf { … }`
taking a function reads its bound from the session: a loop bounded by a value of the response, usually.

## `EXTERNAL_DEPENDENCY` — a library the upload does not carry

An import from outside Gatling, the JVM languages and the project — a Jackson `ObjectMapper`, a signature library, a
company SDK. Find what the simulation does with it. JSON handling is plain JavaScript; a hash or an HMAC is
`k6/crypto`; a company's own signing scheme has to be reimplemented in JavaScript, or the request precomputed. This is
the entry that most often makes a project `MOSTLY_MANUAL`: say what the library does before promising a date.

A library that **encodes the payload** — Avro records built from generated schema classes, a Protobuf message sent
over HTTP — needs the schemas themselves (`.avsc`, `.proto`), which the upload rarely carries: ask for them. Avro's
JSON encoding can be written by hand from the schema; its binary encoding has no K6 module for an HTTP body
(`k6/x/kafka` carries Avro for the Kafka protocol only).
