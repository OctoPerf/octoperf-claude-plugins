---
name: octoperf-octopet-demo/references/failure-signatures
description: Read when a run of the OctoPet demo shows failures, to name each one by its signature in the report, then explain its cause and its fix.
---

# 10. Name each failure by its signature

| Signature in the report | Failure | What the report shows |
|---|---|---|
| `503` on the checkout after about 3 s of waiting, with no `Retry-After` | slow pool (`shop-7`) | the checkout's response time is flat, then climbs steeply once the hits per second reach a ceiling; the `503` is on the checkout only, the catalogue pages keep their response time |
| `409` on the checkout, with the refusal `STOCK_BUSY` in its body; on the HTML front, a redirect to the bag with "Many visitors are buying the same companion right now" | checkout contention (`shop-9`) | the checkout's response time grows with the number of users buying the same variant, while the other requests stay flat. On the HTML front the redirect hides the refusal unless the script asserts the order |
| `502` on the checkout, or checkouts taking about 30 s | slow payment (`shop-1`) | the checkout's maximum and 99th percentile sit near 30 s while its average stays low; about one checkout in twenty fails with `502` |
| category and search responses an order of magnitude slower than on the fixed run, with no error | slow search (`shop-5`) | those two pages are far slower than the rest of the same run, and their response time rises over a long run with orders, at a constant load |
| `429` on every kind of request, with `Retry-After: 1`, from a few users | rate limit (`shop-4`) | the hits per second stall at about 20 whatever the number of users; the errors table shows `429` on all requests. Under `shop-3`, only in the second of this failure |
| `500` on product pages only | server errors (`shop-2`) | about one product page in twenty fails, spread evenly over the test. Under `shop-3`, about one in two hundred over the whole test |
| a JavaScript `TypeError` in the console of a product page (PLAYWRIGHT) | script errors (`shop-8`) | one product page in twenty, each error with its screenshot and trace. A protocol-level script sees nothing: every request answers `200` |
| a Cumulative Layout Shift above 0.1 on the category and product pages, and megabytes per page (PLAYWRIGHT) | heavy pages (`shop-6`) | the Largest Contentful Paint and the layout shift of the Playwright users, and the bytes per page: megabytes, against a few kilobytes on `fixed`. On a protocol-level script the photo requests dominate the bytes |
| response times drifting up over about an hour at a constant load, with no error | memory leak (`shop-10`) | nothing in the first minutes; the drift shows only on an endurance run |

Two signatures are not failures, and stay out of the diagnosis:

| Signature | Name it as | What the report shows |
|---|---|---|
| `503` at once, with `Retry-After: 1` and "Octopet is at its load cap" | the load cap of the instance | refused at once, when the requests in flight pass the cap, per mode or across the instance |
| `429` only past about 1000 requests a second from one address, on any mode | the per-address limit | a crowd behind one address; one load generator at this load does not reach it |

`Retry-After: 1` also comes with the `429` of the rate limit (`shop-4`). Tell them apart by the
status, the moment and the rate: the cap refuses at once when many requests are in flight, and the
rate limit (`shop-4`) refuses from about 20 requests a second from one address.

# 11. Explain each cause and its fix

Each cause and fix below is the shop's own account of its failure, in plain words. The code is
private, so there is no link to it.

- **Slow pool** (`shop-7`). Cause: the checkout keeps its database connection while it waits for
  the payment provider. The pool of connections is small, so a few checkouts at once take all of it,
  and the others queue; past about three seconds in the queue they fail. Fix: hold a connection only
  for the short database work. Take the stock in one short step, pay with no connection held, and
  record the order in a second short step.
- **Checkout contention** (`shop-9`). Cause: the checkout locks the stock of the variant it sells,
  and keeps the lock while the payment runs. Buyers of the same variant wait for each other one
  after another, and past a short wait the checkout is refused. Fix: take the stock with one quick
  update that either succeeds or fails at once, and pay only after it, so the lock lasts a moment.
- **Slow payment** (`shop-1`). Cause: the shop calls the payment provider and waits for its answer
  with no time limit. About one call in twenty never answers, and the checkout waits with it until
  the provider gives up, about 30 seconds later, and fails with `502`. Fix: give the payment call a
  short time limit and retry once, sending the same payment reference on the retry, so a retry
  cannot charge the buyer twice. On the fixed run the same hangs cost a fraction of a second.
- **Slow search** (`shop-5`). Cause: the category and search pages count the sales of each product
  with one query per variant, and each query compares the item ids in a way that stops the database
  using its index. So every sale ever made is read, and the pages get slower as orders pile up. Fix:
  count the sales of all the products on a page in one grouped query, comparing the ids so that the
  index can be used.
- **Rate limit** (`shop-4`). Cause: a filter allows each client address only a few requests a
  second. A load generator sends the requests of all its users from one address, so a handful of
  users exceed the limit together, and the rest are refused with `429`. Fix: keep a per-address
  limit high enough to stop a runaway client only, not a crowd behind one address.
- **Memory leak** (`shop-10`). Cause: every request of the mode is kept in memory, headers included,
  and never released. The memory in use grows with the load, the garbage collector works harder, and
  response times drift up over a long run. The shop never crashes; only a reset empties the memory.
  Fix: keep only a bounded number of the most recent requests, and release what a request no longer
  needs.
- **Server errors** (`shop-2`). Cause: the product page requires a rating from an outside reviews
  service, which fails about one call in twenty. When the reviews fail, the whole page fails. Fix:
  treat the rating as optional, and show the page without it; the buyer can still buy.
- **Script errors** (`shop-8`). Cause: the single-page product view reads the stars of the rating
  without checking that there is one, and the reviews service sometimes gives none. The page then
  throws an error and stops rendering below the product name. Fix: check for a rating before reading
  it, and show the page without one.
- **Heavy pages** (`shop-6`). Cause: two faults in the front. The pictures are full camera photos,
  about a megabyte each, shown in small frames with no declared size, so the page has no room for
  them until they load. The promotional banner is inserted by a script after the page has loaded,
  and pushes the content down. Fix: serve each picture at the size it is shown, declare its width
  and height so its space is reserved, and render the banner with the page.

The load cap and the per-address limit have no fix in the shop: they are the capacity of the
instance. A run that reaches either is done again at a lower load, or when the instance is quieter.
