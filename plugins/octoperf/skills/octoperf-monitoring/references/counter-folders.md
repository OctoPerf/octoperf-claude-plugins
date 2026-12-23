---
name: octoperf-monitoring/references/counter-folders
description: Read when the counters of a monitor must be filed into named folders, to write the groups of organize_monitor_counters, to know how the first matching pattern places each counter, and to see how a pattern matches a counter already filed.
---

# Organize the counters into folders

A selection is a flat list, and on Prometheus or generic JMX that means dozens of
counters side by side — readable by nobody. **`organize_monitor_counters(monitorId,
groups)`** files them into named folders, and this is where you add value the
platform cannot: name a folder for *what it tells the reader* ("CPU & Memory",
"TSDB ingestion", "Scrape health"), not for the metric prefix it happens to share.

Each `groups` entry reads `"<folder name> => <counter path or pattern>"`, the
pattern taking the same `"*"` wildcards. Repeat a folder name to give it several
patterns:

```
["CPU & Memory => process_*",
 "CPU & Memory => go_memstats_*",
 "GC => go_gc_*",
 "Scrape health => prometheus_target_*"]
```

Folders fill in order and a counter joins the first one matching it, so write the
specific patterns before the broad ones — a later catch-all left with nothing is
skipped, while a pattern matching **none** of the collected counters fails the
call before anything moves. A counter no folder matches stays where it is, and a
moved counter keeps its thresholds. A folder name the tree already uses is reused
rather than duplicated.

**A pattern matches a counter by its own name as well as by its full path**, here and
in `set_monitor_thresholds`. Both read the persisted tree, where a counter already
filed into a folder carries that folder
(`"WAL & Disk I/O / prometheus_tsdb_wal_writes_failed_total"`), while discovery only
ever returns the bare `"prometheus_tsdb_wal_writes_failed_total"` — so patterns
written off a preview keep working on a monitor that has since been organized, and
re-running a layout is idempotent. Counter names are not unique (a host running
several `java` processes), and a bare name matches every one of them, exactly as it
would against the flat discovered tree.

It only rearranges what the monitor already collects — it never changes the
selection and **never contacts the agent**, so it is fast. It is still
DESTRUCTIVE on the tree's *shape*: a layout the user arranged in the UI is
replaced by yours, so prefer it right after creating a monitor rather than on one
somebody has already organized.
