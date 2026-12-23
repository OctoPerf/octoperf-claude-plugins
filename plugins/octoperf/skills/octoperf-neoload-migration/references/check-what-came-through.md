---
name: octoperf-neoload-migration/references/check-what-came-through
description: Read once the unconverted list is worked, before validating, to check what the import converted without reporting it, since nothing reports those conversions.
---

# 4. Check what came through, not just what did not

These convert silently and are worth verifying before you hand the
project over. Nothing reports them, so nothing will remind you.

**Extraction scopes.** NeoLoad runs an expression over the whole response,
headers and body at once, while an OctoPerf extractor reads one or the
other — so the scope is settled by running the expression against what the
recording holds. `set-cookie: JSESSIONID=([^;]+)` lands on the headers,
`OAUTH_CLIENT_SECRET:"(.*?)"` on the body although it reads like a header,
and an expression matching neither reads the body. An extractor whose
variable stays at its default through a whole run is worth checking here
first.

**Header case, which the protocol decided and not the project.** An
expression landing on the headers has its header name widened on the way
in — `set-cookie: JSESSIONID=([^;]+)` arrives as
`(?i:set-cookie): JSESSIONID=([^;]+)` — and it has to be. HTTP/2 and
HTTP/3 lowercase every field name by specification, so a project recorded
over either states its header names in lower case, while the JMeter replay
runs over HTTP/1.1 and receives whatever the server sends:

```
Recorded (HTTP/2):   set-cookie: JSESSIONID=5C60C69AE8D0673AB704BDABE47C3456; Path=/
Replayed (HTTP/1.1): Set-Cookie: JSESSIONID=CFB65E00D5791E3E0709E2EBAC5521F2; Path=/
```

Java regular expressions are case-sensitive, so the unwidened expression
matches nothing: the extractor hands back its default value and the
assertion built on it fails — **on a request that answered 200 with a
byte-identical body**, which is what makes it hard to place. Only the
header name is widened, and only where the expression opens on one; the
value stays case-sensitive, `JSESSIONID` and `jsessionid` naming two
different cookies. An expression reaching a header name some other way —
after a `\n`, behind a `(?s).*` — is left alone and is worth widening by
hand when it stops matching.

The same trap reaches anything else copied from a recorded header block:
a `ResponseAssertion` on `content-type: application/json`, a correlation
rule you write from a recorded exchange. Read the case as the recording's
protocol, never as the server's.

**Failing on a missed extraction.** NeoLoad fails a request whose
extraction finds nothing, which is a tick box on the extractor
(`assertionOnNoMatch`) rather than an element. OctoPerf says it with an
assertion, so the pair crosses over together, named
`[NeoLoad] <variable> found` and stated in the query language the extractor
reads: a `ResponseAssertion` on the extractor's own expression for a
regular expression, a `JsonAssertion` on its path with nothing to validate
for a JSONPath, an XPath assertion on its expression for an XPath.
Deleting one as a duplicate of its extractor restores a silent pass.

The query language is what matters here. NeoLoad keeps the expression of
every mode an extractor was ever switched to, so a JSONPath extractor
carries a `regExp` of `(.*)` beside its path — a check built on that
matches anything and can never fail, which reads as a control and is
none.

**Pauses.** A NeoLoad delay carries its own value, and a Virtual User can
overrule it from its runtime parameters — "Override think time", with a
`+/- X %` spread and a percentage factor. Both come over: a delay set to
draw between two values becomes a uniform random think time, an override
replaces the lot. What does **not** come over is a think time NeoLoad
resolved outside the project. If the imported delays look wrong, open the
`delay-action` in the source and compare against the `thinktime-policy`
on its Virtual User before assuming the import lost something — a
`duration="0"` under policy `0` really is a zero pause on both sides.

A think time reading `${__jexl3(${PAUSE_READ} * 130 / 100)}` is that
percentage factor applied to a pause held in a variable: the value is
only known at run time, so the multiplication travels with it. Leave the
arithmetic in integers if you edit it — `* 1.3` evaluates to a decimal,
which the JMeter timer answers with no pause at all rather than an error.

**Session ids carried in the URL.** A NeoLoad server can be set to rewrite
the session id into the path — `;jsessionid=…` rather than a cookie. That
becomes an `URLRewritingModifier` leading the Virtual User, named
`URL rewriting (<parameter>)`, because JMeter scopes it by position and it
has to reach every request below. **Leave it first.** Moving it under a
container, or deleting it as an unfamiliar element, silently restores the
bug it exists to prevent: the recorded ids stay hard-coded in the paths
and the replay works against a session that died with the recording,
which looks exactly like a correlation failure.

NeoLoad scopes that setting to one server and OctoPerf cannot, so a
project whose servers rewrite different parameters gets one modifier each,
all applying throughout. Each only touches the parameter it was given, so
they coexist — but it is worth knowing before you wonder why there are two.

**Multipart requests.** The parts come over one for one, and the
recorded `Content-Type` is dropped on purpose: it carries the boundary
of the browser that recorded it, while the engine rebuilds the parts
behind a boundary of its own. Nothing to repair — but if the server
insists on a charset or a vendor content type, add it back **without**
the boundary.

**Assertions that covered a whole Virtual User.** NeoLoad lets an
`assertions` block hang off a Virtual User or a container, where it is
checked against every request underneath. Those arrive as a
`ResponseAssertion` sitting first in that Virtual User or container
rather than inside a request, which keeps the same reach: an assertion
applies to every request below it. Two things are worth a look — a
container the user later moves takes its assertion along, and a global
assertion on a body fragment (`200`, a page title) now also runs against
the static resources of the page, which may not carry it.

**JSON assertions.** A NeoLoad JSONPath validation checks that the node
**contains** the value; the OctoPerf JSON assertion compares the node
**against** it. They agree when the path points at exactly the value
NeoLoad was looking for, and disagree when the node holds more than
that fragment — where NeoLoad passed, the import now fails. Turn those
into a regular expression: set `regex` on the assertion and widen the
value to `.*fragment.*`.

**Column references.** NeoLoad reads a file variable column as
`${VarName.Column}`; OctoPerf exposes each column as a variable of its
own, so every reference was rewritten to `${Column}`. When two data
files declare a column with the same name, those references now collide.
List the variables with `list_variables` and check for duplicate column
names across CSV variables — if there are any, rename the columns and
patch the references.

Columns named `col_0`, `col_1`, … are not what an import made of them:
that is NeoLoad's own default naming, written when it re-reads a data file
whose first line it is told not to use as a header. It renames the columns
and leaves every `${VarName.Column}` reference pointing at the old names,
so the source project is already broken — in the Controller as much as
here. The imported requests then ask for `${username}` while the variable
offers `${col_0}`, which is faithful rather than wrong. Rename the columns
on the OctoPerf variable, or fix the source and import again; do not
rewrite the requests to the `col_*` names, which says nothing to a reader.

**Comment lines in a generated data file.** A CSV file NeoLoad wrote
itself, from a recording, opens on `#` comment lines naming what it holds:

```
#Accounts file generated by NeoLoad from record
# login ; password
user1;pass
```

JMeter reads those as data rows, so the first Virtual Users sign in as
`#Accounts file generated by NeoLoad from record`. `sanity_check_virtual_user`
catches it — `1 lines in file 'accounts.csv' have inconsistent column
counts` — so run it and read the count as lines to drop. Delete the comment
lines from the file and re-upload with `upload_project_file`; leaving
`ignoreFirstLine` to do it only ever skips one.

**Column counts.** `sanity_check_virtual_user` may report
`N lines in file 'X.csv' have inconsistent column counts (expected: 13)`
on an imported file variable. Check the source before treating it as an
import defect: NeoLoad addresses columns by position and yields empty
past the end of a line, so a project can declare thirteen columns against
a two-column file and never complain. Where that is what happened, the
check is telling you the truth about the NeoLoad project — the eleven
other `${…}` references produced nothing there either. Say so rather than
trimming the declaration, which would hide it and break the references
already rewritten against those names.

**Init and End sequences.** They are not in the Virtual User you are
reading: each became one of its own, wired to the profile as a setUp and
a tearDown. `USER_PATH_SEQUENCE`, in the `unconverted-logic` reference, is
where they are, and the session question it raises is the one to settle
before trusting a login.
