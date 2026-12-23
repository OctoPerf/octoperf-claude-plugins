---
name: octoperf-neoload-migration/references/unconverted-logic
description: Read when the unconverted list reports a JAVASCRIPT_ACTION, TRY_CATCH, FORK, CUSTOM_ACTION, CONTAINER_EXECUTION, SWITCH_FALL_THROUGH, RENDEZVOUS_POLICY, WAIT_UNTIL, STOP_VIRTUAL_USER or USER_PATH_SEQUENCE entry, to rebuild by hand the logic the importer could not convert.
---

# Unconverted logic

## `JAVASCRIPT_ACTION` — translate the API, keep the logic

The script came over verbatim inside a `JSR223Action`, and it does not
run: it is written against the NeoLoad JavaScript API. Translate:

| NeoLoad | JSR223 (Groovy) |
|---|---|
| `context.variableManager.getValue("X")` | `vars.get("X")` |
| `context.variableManager.setValue("X", v)` | `vars.put("X", v)` |
| `logger.debug(msg)` / `logger.error(msg)` | `log.debug(msg)` / `log.error(msg)` |
| `context.currentVU.name` | `ctx.getThreadGroup().getName()` |
| `context.currentVU.id` | `ctx.getThreadNum()` |
| `new com.acme.Whatever()` from the project's `lib` | nothing — the jar is not there |

`context.currentVU` is the object, not `context.currentVirtualUser`:
reading a property off the latter throws
`TypeError: Cannot read property "name" from undefined`. The NeoLoad
library every project ships states both under `scripts/neoload-1.0.js`,
in `__getUserPathName()` and `__getVirtualUserID()` — read it there
rather than guessing at the API.

Switch the action's `language` to `groovy` once translated; the
imported one is set to `javascript` only because that is what the
source was.

Before writing a Groovy script from scratch, `list_snippets` (with
`language` `GROOVY`) and `get_snippet` give ready-made code, built-in or
shared by the workspace: replace its `${1:default}` tab stops with their
value before writing it into the virtual user.

A script calling into a Java class the project shipped in its `lib`
folder cannot be salvaged as-is. Read what it does — it is usually
logging or a small helper — and rewrite the behaviour rather than
porting the class.

The script does run before you touch it — the load generators carry a
JavaScript engine — which is why the failure is a `ReferenceError` rather
than a refusal to start. `ReferenceError: "X" is not defined` is the
signature of this whole section: `X` is either a NeoLoad API object the
table above renames, or a function from one of the libraries below.

`facts.libraries` names the `.js` files the project brought along.
NeoLoad loads every library into the engine and no script names the one
it uses, so a call the source does not define may come from any of them
rather than from the NeoLoad API — worth knowing before hunting for an
equivalent that never existed. Each file travels in the archive under
`scripts/`, so read it and fold what the script needs into the
`JSR223Action`. NeoLoad's own `neoload-<version>.js` is never listed:
nobody wrote it and nobody has to port it. An empty list makes the
NeoLoad API the only suspect.

## `TRY_CATCH` — re-express the recovery

The try branch is a plain container and needs nothing. The catch branch
sits beside it under a marker, and its steps now run **unconditionally**
— which is wrong, and is why it is reported.

`catchesErrors` and `catchesAssertions` say what entered the branch, and
they are re-expressed differently: an error branch is rebuilt from the
preceding requests' error handling set to continue, an assertion branch
from the assertion's own result. Either way, extract the failure into a
variable and wrap the former catch steps in an `IfContainerAction`
testing it. If the catch branch only logged, delete it.

## `FORK` — it runs in parallel, check where it landed

The branches keep running at the same time: the fork becomes a **Parallel
Controller**, and the Virtual User pulls the plugin by naming it. So this
entry is not about something lost, it is about three ways the result
degrades without failing.

- **Position.** The controller behaves only as the **first child** of its
  container. Open the Virtual User and look at where it sits; if steps
  precede it under the same parent, move it or wrap it.
- **Think times.** They make it report incoherent response times, and the
  delays NeoLoad puts between the steps of a branch become exactly that.
  Move them outside the controller, or drop them if the branches were
  meant to fire together.
- **Variables**, when `facts.copiedVariables` is true. NeoLoad gave each
  branch its own; the controller runs them on the Virtual User's, so a
  branch now sees what another writes. Where the branches were meant to be
  independent, give each one variables of its own name. False means
  NeoLoad shared them too, and there is nothing to do.

Response times are reported per branch rather than for the fork as a
whole — `PARENT_SAMPLE` is off, since a migration wants to know which
branch got slower.

## `CUSTOM_ACTION` — find out what the plugin did

A NeoLoad Advanced Action: the project calls a plugin by name and passes
it parameters, the code sits in a jar on the NeoLoad installation. There
is nothing to translate, so `facts.plugin` names it and
`facts.parameters` holds what it was called with. Read the plugin first,
because the three families end very differently:

- **a launcher** — `Java Action`, the Selenium and Tosca runners: it
  drove something outside the protocol layer. Nothing in OctoPerf runs
  it. Ask whether the step mattered to the load, and either drop the
  container or rebuild the work it did as HTTP requests;
- **a monitoring connector** — `DynatraceMonitoringAction`,
  `AppDynamics`, `NewRelic`: recreate it as an OctoPerf monitor with the
  matching typed tool (`create_newrelic_monitor`, and see
  `octoperf-monitoring`), not as an action inside the Virtual User;
- **a protocol or utility helper** — anything computing a value, signing
  a payload, calling an API: usually a `JSR223Action`, using
  `facts.parameters` as its inputs.

`facts.encrypted` names the parameters NeoLoad holds under a key of its
own. They appear in `parameters` with an empty value, which is not the
same as a parameter passed empty — ask the user for those, and leave the
genuinely empty ones alone.

## `CONTAINER_EXECUTION` — the draw survives, the odds do not

NeoLoad plays a container one of three ways, and two of them are a
JMeter controller exactly, so they convert without a word:

| NeoLoad | becomes | reported |
|---|---|---|
| plays all elements in order | a Container | no |
| plays all elements in a random order | a Random Order Controller | no |
| draws **one** element | a Random Container | no |
| draws **several** of many | a Container, in order | yes |
| weights the draw | drawn evenly | yes |

So an entry here means one of the last two, and the facts say which: a
non-empty `drawn` is the draw of several, a non-empty `weighted` is the
weighting. Both can be set on the same container.

**A draw of several** has no counterpart: JMeter draws one element or
plays them all, never three of seven. Every element now runs once, in
order, which moves the load mix without failing anything — no validation
and no run would show it. Rebuild it if the mix matters: a Random
Controller holding sub-containers, or an `IfContainerAction` per element
over a random variable.

**A weighted draw** converts to an even one. `weighted` lists the
elements that carried a weight of their own, each as an `element` and its
`weight`; the ones NeoLoad left at the default are not listed. Rebuild
the ratio with `create_random_variable` over 1-100 and one
`IfContainerAction` per branch, sized to its weight — three-to-one
becomes `<= 25` and `> 25`.

Do not reach for a `LoopContainerAction` here. NeoLoad weights are odds
in a draw, not repetition counts.

## `SWITCH_FALL_THROUGH` — one condition to widen, at the end of the switch

A NeoLoad switch becomes one `IfContainerAction` per case, gathered under
a container named after the switch, and a last one testing that no case
matched — the only way to say *otherwise* with no switch to fall out of.
The switch value is compared as a string to each case value, which is
what NeoLoad does with them.

A NeoLoad switch is **fall-through**: a case whose Break flag is cleared
lets the case below it run as well. That converts on its own, because the
flags are read at import time — the case below accepts its own value
*and* the values of the cases falling into it, so it runs on exactly the
passes NeoLoad ran it on:

```
case Case 1   "${role}" == "Case 1"                            <- Break cleared
case Case 2   "${role}" == "Case 1" || "${role}" == "Case 2"
default       "${role}" != "Case 1" && "${role}" != "Case 2"
```

An entry here is the one arrangement that does not settle itself: the
**last** case has no case below it to fall into, and nothing states
whether NeoLoad then runs the default. It does not here — the default
keeps testing that no case matched.

`caseValue` names the case. If the project relied on the default running
after it, remove that value's `!=` term from the default's condition so
both run on it. If it relied on nothing after it, there is nothing to do:
the tree already says so.

A case switched off in NeoLoad arrives switched off, and the default's
condition does not mention it — a case that does not run matches nothing,
so the default answers for its value. Nothing to do there either; it is
worth knowing only because a disabled `IfContainerAction` in the middle
of a switch is not a leftover.

## `RENDEZVOUS_POLICY` — confirm the numbers, the barrier is already there

The meeting point converted: OctoPerf has a rendezvous action, and every
step naming the same NeoLoad `rendezVousName` landed on the same one.
Nothing to rebuild.

What is reported is the release policy, because NeoLoad does not put it in
the project — how many users the rendezvous waits for, and for how long,
are set in the Controller. The import chose **every user, released after
30 s, across the whole test**, which is what a NeoLoad rendezvous does by
default. Ask what the run being migrated actually used and patch the
`RendezVousAction` if it differs; a barrier that releases at the wrong
threshold changes the test without failing it.

## `WAIT_UNTIL` — make it wait, not spin

A NeoLoad wait converts to the loop that says the same thing: a while
container running **while the condition does not hold**, named
`[NeoLoad] wait until …`. The condition itself came over whole.

**It arrives switched off, and leaving it that way is safe.** A NeoLoad wait
holds no steps of its own — the grammar gives it a condition and nothing
else — so the loop comes over with an empty body, and an empty while loop
runs until the test ends. Enable it once you have put the two things below
inside it, not before.

Two things have to go inside it, and without them the loop is wrong
rather than approximate:

- **Something that re-reads the value on each pass** — the request, the
  Poll Queue action or the JSR223 that made the value change. A while
  container re-evaluates its condition but nothing else, so on its own it
  spins on what the expression already evaluated to.
- **A pause**, or the loop burns a core doing nothing.

And the timeout has no equivalent: NeoLoad gives up after
`facts.timeoutSeconds`, a JMeter loop never does. Add a counter and leave
the loop when it runs out, or the users wait as long as the test lasts.

The condition is wrapped in `${__groovy(…)}` and has to stay wrapped: a While
controller does not evaluate its condition, it ends the loop only when the
rendered text is the string `false`. A bare comparison renders to something
like `"done" != "done"`, which is not that string, so an unwrapped loop never
ends however well its body is filled in.

Waits usually come with the queues and forks around them — NeoLoad pairs
them, since what a user waits for is generally what another produces.

## `STOP_VIRTUAL_USER` — the stop works, the restart is gone

Reported only for the variant that asked NeoLoad to start a replacement
user. The stop itself came over and runs: the marker
`[NeoLoad] stop virtual user` is a working `JSR223Action` calling
`ctx.getThread().stop()`, so **leave it alone**. What has no equivalent
is the second half — JMeter takes its thread count from the load policy,
not from a step in the script.

Ask what the replacement was for. Keeping the user count up during the
run is a load shape (see `octoperf-scenario-composition`), not an action.

No facts: NeoLoad records nothing about the replacement user beyond
having asked for one.

## `USER_PATH_SEQUENCE` — check whether the setup still shares a session

A NeoLoad user path runs three sequences, and the project spells out what
each is for: the init holds *"elements executed once when the Virtual
User starts"*, the actions *"elements repeated until the Virtual User
stops"*, the end *"elements executed before the Virtual User stops"*.

An OctoPerf Virtual User is only the repeated part, so the import splits
the user path in three. `Foo` keeps the repeated sequence — the name the
population points at — and `Foo - Init` and `Foo - End` become Virtual
Users of their own, attached to the profile as its **setUp** and
**tearDown**. Both are reported whatever happened, because two things
about them are decisions rather than translations.

```json
{"@type": "NeoLoadSequenceFacts", "sequence": "init", "virtualUser": "Foo - Init"}
```

**The session is the one to check first.** A setUp is a thread group of
its own, so its cookies and its JMeter variables never reach the
iterations. If the Init only warms a cache or writes a fixture row, that
is fine and there is nothing to do. **If it signs in, the login is now
useless** — the Actions run in a different thread, with an empty cookie
jar, and every request replays unauthenticated.

When the session matters, undo the wiring and keep the sequence inside
the user's own thread:

1. Clear `setUp` on the profile (`patch_virtual_user` is not the tool
   here — the setting lives on the scenario's user profile, so
   `patch_scenario`).
2. In `Foo`, at the very top, add a **Once Only Controller** holding a
   **`LinkAction`** pointing at `Foo - Init`.

That runs the Init on the first iteration of each thread — same thread,
same session, once per user, which is exactly what NeoLoad did. The
`LinkAction` keeps the steps in their own Virtual User rather than
copying them, so `Foo - Init` stays the one place to edit them.

There is no equivalent for the End: JMeter has no "last iteration only"
controller per thread. A tearDown is the closest thing, and it breaks the
session the same way — so if the End had to run in the user's session
(a logout that must carry the cookie), say so and leave it out rather
than replay it somewhere it means nothing.

**How many threads run the setUp is the second decision.** The import
writes one thread, one loop. NeoLoad ran the Init once per virtual user,
so if the Init provisions per-user data, the count has to match the
users the profile ramps to — no population states it, and guessing high
doubles the fixture data.
