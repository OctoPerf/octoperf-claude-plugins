---
name: octoperf-loadrunner-migration/references/check-what-came-through
description: Read once the unconverted list is worked, before validating, to check what the import converted without reporting it, since nothing reports those conversions.
---

# 4. Check what came through, not just what did not

These convert silently and are worth verifying before you hand the
project over. Nothing reports them, so nothing will remind you.

**Servers the browser talked to, not the application.** A recording made
in an everyday browser carries the traffic that browser sent for itself:
extension updates, profile sync, safebrowsing, captive-portal checks.
They convert like any other request, so a converted user sends them for
real — from every load generator, for the whole run. `web-login-logout`
imports with five servers and one of them is the application: the other
four are Chrome. Across the corpus, 678 URLs reach 28 such hosts in 47 of
its 222 script folders, led by `detectportal.firefox.com` at 198 and
`firefox.settings.services.mozilla.com` at 166.

So read the project's **server list before the action tree**: a hostname
nobody in the room recognises is one of these. Then work in that order —
**the requests first, the servers after**. `delete_unused_http_servers`
only removes a server nothing points at, so running it on a freshly
imported project deletes nothing at all: every one of those hosts is held
by the request that recorded it. In `web-login-logout` each of the four
is held by exactly one. Delete those four requests and the same call then
takes all four servers.

Look hardest at the ones sitting *inside* a transaction. This script
fetches a Chrome plugin manifest inside `Username` and posts a Chrome sync
status inside `Login`, where they inflate response times somebody will
later read as the application's.

**The load shape.** A Controller schedule is an ordered list of
actions, and the profile it became is a reading of them rather than a
copy of a named shape. One start, one hold and a way down became a
ramp-up: `Start 50 Vusers, 5 every 10 seconds` is ten batches, so the
ramp is 100 seconds and not the 50 you get by multiplying the wrong pair.
A schedule that starts Vusers **more than once** — five `Start 10` in a
row — became a drawn curve instead, because nothing in a Controller
schedule makes the steps equal and a named staircase would need them to
be. Open the profile and check the curve climbs where you expect.

**Which schedule was read.** A `.lrs` always carries both a global
schedule and one per group, and the per-group ones go stale: 65 of the
corpus's 92 state a Vuser count the group does not have, a group of ten
routinely claiming one. The import reads the global schedule when the
scenario has one and the per-group schedules only otherwise. If the load
looks a tenth of what you expected, that is the mistake to rule out — but
rule it out in the `.lrs`, not in the imported profile.

**How the Vusers were split.** Under a global schedule every group ramps
over the *scenario's* ramp duration, not its own: 30 of 50 Vusers still
take the 100 seconds the scenario takes to start all 50, because the
Controller issues its batches across the groups. A group holding one
Vuser out of a hundred keeps that Vuser — a share is never rounded down
to nobody.

**Parameters the script writes.** A `lr_save_string` with a literal
became a constant variable of that name, so a request referring to
`{TransName}` resolves where before it resolved to nothing. Check the
variable list against the names your requests use: a reference with no
variable behind it sends the literal `${TransName}` to the server, which
a validation run shows as a puzzling 404 rather than as a missing
variable.

**Random picks out of an extracted list.** `lr_paramarr_random("productId")`
became a **second extractor** beside the one that fills the array — same
expression, its own name, and OctoPerf's match number for "one occurrence
at random". Beside rather than instead, because a script routinely reads
the whole array as well. If you see two extractors on one request with
identical expressions, that is why; deleting the one with match number
`-1` breaks whatever reads the full list.

**What a capture reads.** VuGen scopes an extractor and a check with
`Scope=` or `Search=`, and the two spellings mean the same thing.
`Cookies` and `Headers` became an extractor on the response **headers** —
a cookie reaches a client in a `Set-Cookie` header, so a session
correlated with `"Scope=Cookies"` reads them. `Body`, and a call naming
no scope at all, became one on the body. `All` searched both, which an
OctoPerf extractor cannot, and lands on the **body**. So a value
correlated out of a header with `Scope=All` is the one capture to
re-point by hand: the tree and the expression both look right and the
variable comes back empty, several steps before anything fails.

**Content types.** `EncType=` is where VuGen keeps a request's content
type — 1564 call sites in the corpus against four that set a
`Content-Type` header themselves. An OctoPerf post body knows two
shapes, form encoding and multipart, so an `application/json` or
`text/xml` body travels as a body plus a `Content-Type` header. If a
POST is refused as a form, check that header survived your edits.

**Page assets.** The importer follows the script's own structure, so the
recording level is visible in the tree. An `EXTRARES` run is a page
*property* and became `downloadResources` on one request — OctoPerf
re-reads the response and fetches what it names, which is not
byte-for-byte the recorded list. A `Resource=1` call is a *call* and
became a request of its own. So a HTML-mode recording gives a compact
tree that fetches slightly different assets, and a URL-mode one gives an
explicit tree that fetches exactly the recorded set. Neither is wrong;
know which you have.

**URLs recovered from snapshots.** In an HTML-mode script every
`web_link` and `web_image` got its URL from `data/tNN.inf`, and that URL
is the request the click produced — including anything the recording
carried in it. A path like
`/actions/Catalog.action;jsessionid=FFEA949193A1ECEF837C64920ABBAB83`
is a session id baked into the path, faithful to the recording and
useless on replay. Those are what `octoperf-auto-correlation` is for,
and they will not be in `unconverted`.

**Headers that last.** `web_add_header` applies to the next request and
`web_add_auto_header` to every request until reverted. Both crossed
over, but they are easy to confuse when reading the result: an
`Authorization` on every request of a script that set it for one is the
symptom.

**Think times.** A `lr_think_time` converted to the pause it takes at
**replay**, not the number it names. `default.cfg` decides: `[ThinkTime]
Options=NOTHINK` switches think time off for the whole script, and a
factor multiplies what is left. A script full of `lr_think_time(7)` that
imported with no delays at all is a script whose own configuration
switched them off. Check the `.cfg` before assuming the import lost
them.

**Parameters that share a file.** Two `.prm` parameters reading the same
`.dat` with `SelectNextRow="Same line as …"` became **one** CSV variable
with two columns, which is what keeps a login paired with its password.
The column names come from the parameters, never from the file's header
line — a script references `{AOS_URL}` while its `.prm` says
`ColumnName="Col 1"` and the file's header says `AOS_URL`. If a variable
resolves to the wrong column, that is where to look.

**Unique parameters.** `SelectNextRow="Unique"` is the only selection
that guarantees a value goes to one virtual user and no other, so it
became a **shared** CSV variable; everything else became one private to
each user. Getting that backwards is how a hundred users log in as the
same account.
