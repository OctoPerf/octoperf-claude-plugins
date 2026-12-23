---
name: octoperf-katalon-migration/references/unconverted-requests
description: Read when the unconverted list reports a RUNTIME_VALUE, UNRESOLVED_SERVER, UNSUPPORTED_BODY, REQUEST_OBJECT_API, REQUEST_TIMEOUT, UNRESOLVED_CALL or HTTP_CACHE entry, to finish the request, its body, its timeout, the call it names or its cache by hand.
---

# Unconverted requests

## `RUNTIME_VALUE`, `UNRESOLVED_SERVER`, `UNSUPPORTED_BODY`, `REQUEST_OBJECT_API`, `REQUEST_TIMEOUT` — finish the request

What the Web Service route could not settle about a request:

- `RUNTIME_VALUE`: a request variable known only when the script runs.
  Define it in OctoPerf — a variable, or an extractor on an earlier response.
- `UNRESOLVED_SERVER`: the scheme, host or port is computed. No action was
  created: rebuild the request on the right server.
- `UNSUPPORTED_BODY`: a body or parameter left out. Add it to the action.
- `REQUEST_OBJECT_API`: the request object was changed through a method the
  route does not read. Apply the change to the action by hand.
- `REQUEST_TIMEOUT`: OctoPerf does not set a timeout per request. Tell the
  user, and decide together whether the run's timeouts are enough.

## `UNRESOLVED_CALL` — find what was called

A called test case or keyword the project does not hold, or one named only
when the script runs. Ask the user for it, or write what it did in place.

## `HTTP_CACHE` — no cache on the profile

A Virtual User sending the same GET twice. The scenario the import creates
already runs it without cache; any profile you create for it needs a cache
size of 0 too.
