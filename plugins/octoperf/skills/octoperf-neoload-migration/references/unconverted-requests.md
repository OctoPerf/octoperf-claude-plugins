---
name: octoperf-neoload-migration/references/unconverted-requests
description: Read when the unconverted list reports an HTTP_PUSH, MEDIA_STREAM, PLUGIN_REQUEST, SOAP_ENVELOPE, BINARY_BODY, WEBSOCKET_PUSH or XPATH_ASSERTION entry, to rebuild that request, its message, its pacing or its check by hand.
---

# Unconverted requests

## `HTTP_PUSH` and `MEDIA_STREAM` — the call is there, the pacing is not

Three NeoLoad actions are a request plus something done with the answer.
All three keep the request, so the server is still called and the URL
still exercised; what is reported is the part that was the point.

- **Polled** (`pushType` = `POLLING`). NeoLoad asked again and again and
  cut messages out of each answer. This one rebuilds: wrap the request in
  a loop with a pause and add a regular expression extractor.
  `messageSplitter` is the very expression NeoLoad split the messages
  with — reuse it verbatim rather than writing one.
- **Streamed** (any other `pushType`). NeoLoad held one answer open and
  read messages as they arrived. This one does not rebuild: a JMeter
  sampler reads a response to its end before handing back, so a stream
  the server keeps open stops the Virtual User instead of feeding it.
  Poll an endpoint if the application offers one; otherwise leave it out
  and say so.
- **Played** (`MEDIA_STREAM`, a `NeoLoadMediaFacts`). A media stream
  paced to a bitrate, buffering `bufferSeconds` ahead and stopping where a
  viewer would — `durationStrategy` `PLAY_ALL` means it played to the end,
  anything else means it stopped after `durationSeconds`. The request now
  pulls the whole file as fast as the link allows — the same bytes in a
  fraction of the time, which a CDN answers quite differently. If the test
  was about delivery, rebuild the pace with ranged requests and pauses
  between them.

A polled or streamed action can also hold steps of its own in NeoLoad —
what it ran on each message it cut out. Those are not brought over: there
is nowhere for them to go until the loop around the request exists, and
planting them beside the request would run them once instead of once per
message. Open the action in the NeoLoad project before rebuilding a poll,
and put them inside the loop you build.

Ask before rebuilding a stream or a media action: both are cheap to
leave out and expensive to fake, and a test that was never about
delivery does not need either.

## `SOAP_ENVELOPE` — paste the message in

A SOAP call generated from a WSDL arrives as an HTTP POST with the right
server, path, `Content-Type` and `SOAPAction`, and its envelope
assembled from the operation's parameter tree — NeoLoad describes the
message rather than storing it, so the import builds it.

An entry means the description was not enough: an `rpc` or `encoded`
operation, or one carrying a SOAP header block, whose message needs the
schema the WSDL held and the project does not carry. The request travels
with its address and headers, so what is missing is only the body. Take
the envelope from the WSDL `facts.wsdl` names, or from a capture of the
original call, and paste it into the request. `version`, `style` and
`use` say which shape the message had — an `rpc` style or an `encoded`
use is why it could not be assembled.

Two things worth knowing whichever way it arrived:

- **A recorded SOAP call is a plain request.** A proxy sees a POST with
  an XML body, so it converts like any other and none of this applies.
- **A 200 is not a success.** A SOAP fault comes back in the body, often
  with a perfectly ordinary status. Add a response assertion on
  something the answer contains — the result element, not the status.

## `PLUGIN_REQUEST` — re-record, do not repair

`facts.plugin` names the protocol — FORMS, AMF, GWT, Siebel, RTMP,
Hessian — and `facts.transport` what it spoke over, which decides what
came with the marker.

Over **plain HTTP**, the marker is a real request with the right method,
path, server, headers, extractors and assertions, and **no body**. That
skeleton is worth keeping as documentation of the sequence, but it will
not replay.

The same plugins also speak over WebSockets, raw sockets and server
pushes, and those leave a named marker holding nothing — there is no
request to rebuild a skeleton from. The answer is the same either way.

Do not attempt to reconstruct the payload from the base64 dialog. Tell
the user this protocol needs a fresh recording, and point them at the
HAR import for the parts that speak HTTP.

## `BINARY_BODY` — rebuild it from the endpoint

A recorded body made of bytes no text body can carry: a protocol buffer,
an uploaded image, a compressed payload. The importer refuses to force
it through a decoder, which would post a body full of replacement
characters and fail against the server without saying why — so the
request comes over **with no body at all**. `facts.bytes` gives the size
of what was dropped, which is the first thing to weigh: a handful of
bytes is a protocol buffer worth skipping, a megabyte is an upload worth
rebuilding.

A binary frame inside a **WebSocket** message lands here too, with no
facts: the payload is left empty rather than decoded. Load it from a file
on the Single Write sampler, or rebuild it from what the endpoint
expects.

There is no way back from the recording alone. Ask what the endpoint
takes. A protobuf usually means the request is worth skipping rather
than replaying; an upload is better rebuilt as a multipart request with
`upload_project_file`.

## `WEBSOCKET_PUSH` — the connection works, nothing reads it

The connection and the messages sent on it convert on their own: a
NeoLoad channel becomes a Luminis **WebSocket Open** sampler, and each
message a **WebSocket Single Write**, payload and correlated variables
included. What does not convert is what NeoLoad never wrote down.

**Reads.** NeoLoad records what the server pushed into a file the
channel points at, not into actions — `facts.pushedMessages` is how many
it captured, and `facts.connection` names the channel. Zero means the
recording caught none, not that the server sends none. A replay that only
writes never consumes an answer, so add a **WebSocket Single Read**
wherever the script needs one: after a request whose reply it uses, and
once per pushed message it
should wait for. `patch_virtual_user` plants them; the samplers reuse
the open connection, so leave their `server`, `port` and `path` empty
and `createNewConnection` false, exactly as the writes have them.

**The close.** NeoLoad ends the connection with its container rather
than with an action, so nothing marks it. Add a **WebSocket Close** at
the end if the connection should not outlive the iteration — harmless
to omit for a single-iteration test, a leak across a long run.

Do not invent how many reads there should be. Ask what the script is
meant to wait for: a chat client draining every push and a trading
client reading one quote per order are the same recording and different
tests.

## `XPATH_ASSERTION` — the node is checked, the regular expression is not

NeoLoad validates a response against a single XPath node, and the check
crosses over whole: OctoPerf's own model holds no XPath assertion, but
JMeter ships one, so it travels as a generic action the way the URL
rewriting modifier does. A plain pattern narrows the expression —
`(//title)[contains(., 'Yours')]` — which is what NeoLoad reads a node and
a pattern as, and an empty pattern narrows nothing, being the existence
test it is on both sides. Nothing is reported for either.

An entry here is the one half that cannot travel: a **regular expression**
on the node, which NeoLoad writes under `assertion-plugin-response`. XPath
1.0 has no such predicate, so the node is checked for its presence and
`facts.expression` hands over the expression that was checking its
content. Two ways to finish it, and the first is usually enough:

- fold a plain equivalent into the expression by hand —
  `(//status)[contains(., 'OK')]` where the original matched `OK|Ok`;
- or add an `XPath1VariableExtractor` with the same expression and work
  from the variable, when what matters is the value rather than a pass.

A negated check reports the same way and matters more: until it is
finished, the request passes on responses the original rejected.
