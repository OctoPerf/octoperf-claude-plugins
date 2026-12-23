---
name: octoperf-gatling-migration/references/scenario-rewrite
description: Read when you write a Gatling simulation as a K6 Virtual User file, using the table of each Gatling call and its K6 form, then the feeders and the protocols the file needs.
---

# 3. Rewrite the scenario

One K6 file per simulation, one exported function per Gatling scenario, helpers as further `.js` files the entry
script imports. The platform generates `./octoperf.js` beside them.

**Export a `default` function too**, calling the main scenario's: a validation runs the default export, where the
scenario's profiles run the named functions through `exec`.

```js
export function OctoPetSimulation() { … }        // exec of the K6 scenario, one per Gatling scenario
export default function () { OctoPetSimulation(); }  // what validate_virtual_user runs
```

| Gatling | K6 |
|---|---|
| `http.baseUrl("https://shop")` | a constant variable: `create_constant_variable(BASE_URL)`, read as `__ENV.BASE_URL` |
| `http.header(…)`, `acceptHeader`, `userAgentHeader`, `headers(Map)` | a shared `params.headers` object passed to every call — a setting written twice keeps the last one, and a `baseUrl` ending on `/` joins a path opening on one without doubling it |
| `http.check(status().is(200))` on the protocol | applies to every request: a small `request()` helper that sends and checks |
| `System.getProperty("baseUrl", …)`, `System.getenv(…)`, a Typesafe `ConfigFactory` | the settings of the run: constant variables (`__ENV`), secret variables for credentials; a load setting goes to the scenario, a threshold to `options.thresholds` |
| `http("Home").get("/")` | `http.get(\`${BASE}/\`, { ...params, tags: { name: 'Home' } })` — the `name` tag is the request name in the report |
| `http("Page #{page} / #{total}")` — a name built from the session | a fixed `name` (`'Page n / total'`): every distinct name is a line of its own in the report |
| `.basicAuth(user, password)` | `Authorization: \`Basic ${encoding.b64encode(\`${user}:${password}\`)}\`` from `k6/encoding`, the password in a secret variable |
| `.post(…).body(StringBody("…")).asJson` | `http.post(url, JSON.stringify(…), { headers: { 'Content-Type': 'application/json', Accept: 'application/json' } })` — `asJson` sets both |
| `.queryParam("origin.city", "besko")`, `.queryParamMap(…)` | the query string of the URL, each value through `encodeURIComponent` |
| `ElFileBody("create.json")`, `RawFileBody`, `PebbleFileBody` | upload the file with `upload_project_file`, read it once at init with `open('create.json')`, substitute its EL in the script — `template.replaceAll('${id}', id)` in plain quotes, since a template literal would read `${id}` as its own |
| a body a DTO builds — `toJson(CourtHouseRequestBody.builder()…build())` through Jackson | the object in JavaScript under its `@JsonProperty` names (`courthouse_name`), then `JSON.stringify`; `@JsonInclude(NON_NULL)` leaves the nulls out, `ALWAYS` keeps them |
| a helper building headers with a `switch` — `getHeaders(26)` | read every `case` it runs through: one without `break` falls into the next, whose headers it adds or replaces |
| a GraphQL query in a `StringBody` — `{"query": "mutation {\n …}"}` | the query in a template literal, sent as `JSON.stringify({ query, variables })`; a `200` carrying `errors` is a failure: check `r.json('errors') === undefined` |
| `formParamMap(map).asFormUrlEncoded()`, `formParamSeq(Seq(("k", "v")))` | the pairs as the body object: `http.post(url, { grant_type: 'password', … })` encodes it and sets the content type |
| `formParam`, `formUpload("file", "invoice.pdf")` | a form object; `http.file(open('invoice.pdf', 'b'), 'invoice.pdf')` for the upload |
| `asMultipartForm()` with `RawFileBodyPart("file", "data/ncsp.csv")`, `StringBodyPart("request", "…")` | the same form object, one key per part: `{ file: http.file(ncsp, 'ncsp.csv'), request: '…' }`, the file read once at init with `open('ncsp.csv', 'b')` and uploaded as a project file — opened in binary, it is sent whole and is no CSV variable to declare |
| `.authorizationHeader("Bearer " + token)` on the protocol | a secret variable holding the token, in the shared headers |
| an abstract simulation holding the protocol and the `setUp`, a subclass holding the scenario | one K6 file: the protocol and the load come from the base, the journey from the subclass |
| `check(status().is(200))` | `check(res, { 'Home 200': r => r.status === 200 })` |
| `check(status().in(200, 404))` | the same check, and `responseCallback: http.expectedStatuses(200, 404)` on that request — otherwise the 404 Gatling accepts counts in `http_req_failed` and trips its threshold |
| a request with no status check | Gatling checks it anyway — a status of 200 to 209 or 304 — and fails the request otherwise: write that check, or the failure only shows in `http_req_failed` |
| `jsonPath("$.id").exists()` | `check(res, { 'id': r => r.json('id') !== undefined })` |
| `jsonPath("$..errors").notExists()` — recursive descent | a walk of `res.json()` for the key, at any depth: GJSON has no `..` |
| `jsonPath("$.token").saveAs("token")` | `const token = res.json('token')` — K6 selects with GJSON (`data.0.id`), not JSONPath (`$.data[0].id`) |
| `jmesPath(…)` | the same, rewritten as a GJSON path or as plain JavaScript over `res.json()` |
| `regex("id=(\\d+)").saveAs("id")` | `const id = (res.body.match(/id=(\d+)/) || [])[1]` |
| `regex(…).findAll`, `.findRandom` | `[...res.body.matchAll(/…/g)].map(m => m[1])`, then one drawn at random |
| `css("a:contains('MacBook Pro')", "href")` — a link found by its text | `parseHTML(res.body).find('a').toArray().find(a => a.text().includes(name)).attr('href')`; the name from the feeder goes in the JavaScript, not in the selector |
| `css("input[name=csrf]", "value").saveAs("csrf")` | `parseHTML(res.body).find('input[name=csrf]').attr('value')` from `k6/html` |
| `headerRegex("Location", "(.*)").saveAs("url")`, then `.get("#{url}")` | `res.headers.Location`; Gatling puts a URL without a scheme after the `baseUrl`, so do the same: `url.startsWith('http') ? url : \`${BASE}${url}\`` |
| `header("Location").saveAs(…)`, `bodyString`, `substring(…)` | `res.headers['Location']`, `res.body`, `res.body.includes(…)` |
| `#{token}`, `${token}` | the JavaScript variable holding it — a template literal |
| `#{randomUuid()}`, `#{currentTimeMillis()}`, `#{items.random()}` | `crypto.randomUUID()` (the global Web Crypto API), `Date.now()`, `items[Math.floor(Math.random() * items.length)]` |
| `feed(csv("users.csv"))` | a CSV variable (`upload_project_file` + `create_csv_variable`), `row('users')` at the point of the `feed` |
| `pause(2)`, `pause(1, 3)` | `sleep(2)`, `sleep(1 + Math.random() * 2)` |
| `pace(10)` | measure the iteration and `sleep` what is left of the ten seconds |
| `group("Checkout") { … }` | `group('Checkout', () => { … })` |
| `repeat(5) { … }`, `foreach(list, "item") { … }` | a `for` loop |
| `asLongAs(cond) { … }`, `during(d) { … }` inside the scenario | a `while` loop — `during` over a clock you read with `Date.now()` |
| `doIf`, `doIfOrElse`, `doSwitch` | `if`, `switch` |
| `randomSwitch(60.0 -> a, 40.0 -> b)`, `uniformRandomSwitch`, `roundRobinSwitch` | a weighted `Math.random()` draw, an even one, `exec.scenario.iterationInTest % n` |
| `exitHereIfFailed`, `exitBlockOnFail { … }` | `if (!check(…)) return;` — ends this iteration, as the Gatling user ends |
| `before { … }` / `after { … }` | `export function setup()` / `export function teardown(data)` — once **per load generator**: a run on several recreates what `setup()` creates on each, so keep a one-off preparation (creating a collection, loading a dataset) out of the test when the run spreads |
| `session.set("page", 1)`, a value kept across the loop | a module-scope variable: per VU, it survives from one iteration to the next |

**An extraction that finds nothing fails the Gatling request**, and the chain goes on with an unresolved EL. Check
the extraction in K6 and end the iteration on a miss — `if (!check(ids, { 'productId found': i => i.length > 0 }))
return;` — rather than sending the next request with `undefined` in it.

**A failed check is not a failed request in K6.** Gatling marks a request KO when one of its checks fails; K6 records
the check apart and the request stays green. OctoPerf reports both — errors from the requests, assertion failures
from the checks — so a failing `status().is(200)` shows up as an assertion failure, not an error. Say it once when you
present the result.

## Feeders

`csv`, `tsv` and `ssv` feeders become CSV variables: upload the file with `upload_project_file`, declare it with
`create_csv_variable`, and read it with `row('<variable name>')` — quote the name literally, or the file is never
downloaded to the injector. A Gatling feeder file opens on its header line: pass the columns as `names` and set
`ignoreFirstLine`, so the header is not read as a row. The strategies:

| Gatling | K6 on OctoPerf |
|---|---|
| `.queue` (the default), `.circular` | `row(name)` — one row per iteration within the injector, wrapping at the end: `.queue` never runs out, where Gatling would stop |
| `.random` | `const rows = csv(name)` at init, `rows[Math.floor(Math.random() * rows.length)]` |
| `.shuffle` | `row(name)` over a shuffled copy of the file — or `.random`, which the user rarely tells apart |

Pick the `scope` of the CSV variable from what the feeder holds. A feeder handing each user a record of its own —
accounts, orders — is unique test data: `SHARED` (the default), which splits the file between the injectors. A
feeder walked whole — `foreach` over its records, `readRecords` turned into a list, the categories or pages every
user browses — is reference data: `PRIVATE`, which sends the whole file to every injector, and the script loops
over `csv(name)`. Never inline such a file as a constant array in the script: the data leaves the project, and the
next edit of the file no longer reaches the test.

A feeder over files the run finds on disk — an iterator over a directory, each record naming a file that
`RawFileBody("#{file}")` sends — reads files the upload does not carry: ask for them, upload them as project files
named on a pattern (`batch-1.json` … `batch-<n>.json`), and open them at init in a loop up to a constant variable —
`octoperf://skills/k6-scripting`, files opened at init. Each file sent once, by users sharing the iterator, is
`shared-iterations` over the file count.

A feeder whose file is named at run time — `csv("users-${getenv("ENV")}.csv")` — reads one file per environment: pick
the one of the target, and ask for it when the project does not carry it; a CSV variable names a fixed file.

`Random(seed)` drawing values from a seed of the feeder repeats the same draws for the same seed; `Math.random()` cannot be
seeded. Write a small seeded generator (mulberry32 is ten lines) when the reproducibility matters, and say that the
sequence is not the JVM's.

A counter generated in code — `generateSequence(1L) { it + 1 }`, `Iterator.from(1)` — is
`exec.scenario.iterationInTest + 1` from `k6/execution`: unique on one load generator; add `run.injectorId` from
`./octoperf.js` when several share the scenario. A random one (`Iterator.continually(Map("id" -> UUID…))`) is
`crypto.randomUUID()` in the iteration.

A `jsonFile` feeder becomes a `SharedArray` over `JSON.parse(open('users.json'))`. A `redisFeeder` reads through
`k6/x/redis`, a `jdbcFeeder` to Postgres or MySQL through `k6/x/sql` (the K6 binary carries both drivers); anything
generated in code is `CUSTOM_CODE`.

## Protocols the K6 binary carries

| Gatling | K6 module |
|---|---|
| `ws("…").connect(…)`, `sendText`, `await(…)(check)` | `k6/websockets` |
| `grpc(…)` (phiSgr/gatling-grpc) | `k6/net/grpc` — `client.load` over the `.proto`, or `client.connect(addr, { reflect: true })` |
| JDBC (galax-io plugin), `jdbcFeeder` | `k6/x/sql` with `k6/x/sql/driver/postgres` or `k6/x/sql/driver/mysql` |
| Redis | `k6/x/redis` |
| Kafka (galax-io plugin) | `k6/x/kafka` |

Anything else — SSE, JMS, MQTT, AMQP — is not in the binary:
see the `SSE` and `NON_HTTP_PROTOCOL` entries of the `unconverted` reference.

The plugins' constructs, each checked on the K6 binary against a real broker, database and server:

| Gatling plugin | K6 |
|---|---|
| `kafka("…").send(key, value, headers)` | `new Producer({ brokers, topic }).produce({ messages: [{ key, value, headers: { 'test-header': 'test_value' } }] })`, key and value through `registry.serialize({ data, schemaType: SCHEMA_TYPE_STRING })` |
| `.requestReply().requestTopic(a).replyTopic(b)` | produce on `a`, then `new Consumer({ brokers, topic: b, partition: 0, offset, maxWait })` and keep the message whose key is the one sent — the plugin matches a reply by key; `.check(jsonPath(…))` reads `JSON.parse(registry.deserialize({ data: reply.value, schemaType: SCHEMA_TYPE_STRING }))` |
| the topics a test writes to | created in `setup()` with `AdminClient.createTopic` when the broker creates none on demand |
| `jdbc("…").rawSql(…)`, `.insertInto(table, cols).values(Map)` | `db.exec(sql)`, `db.exec('INSERT … VALUES ($1, $2)', …)` — Postgres placeholders, in the column order |
| `.queryP("… WHERE ID = {id}").params(Map.of("id", 20))` | `db.query('… WHERE ID = $1', 20)`: each named parameter becomes a positional one |
| `.call("PROC").params(…)` | `db.query('SELECT PROC($1, $2)', …)` for a function, `CALL PROC(…)` for a procedure |
| `.batch(insertInto…, update…)` | the statements between `db.exec('BEGIN')` and `db.exec('COMMIT')` |
| `.check(simpleCheck(NonEmpty), allResults().saveAs(…))` | the rows `db.query` returns: `rows.length > 0` |
| `grpc("…").rpc(Service.getMethod()).payload(…)` | `client.invoke('package.Service/Method', message, { metadata, tags: { name } })`, the message in the JSON names of the `.proto` |
| `.check(statusCode().is(Status.Code.NOT_FOUND))` | `r.status === grpc.StatusNotFound` |
| `.check(extract(m -> m.getData()).saveAs(…))` | `res.message.data` |
| `.headerEL(key, "#{token}")` on the protocol | the `metadata` of every `invoke` |
| `.target(otherChannel)` | a second `grpc.Client`, connected to that address |

A plugin's own examples often start an in-process server in the simulation — `TestServer.startServer(8080)` in the
initializer — or run on an embedded database (`jdbc:h2:mem:`): they test the plugin, not a system. Migrate the
calls, and point them at the service the user actually tests.
