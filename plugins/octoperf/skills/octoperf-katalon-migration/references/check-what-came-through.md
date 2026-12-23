---
name: octoperf-katalon-migration/references/check-what-came-through
description: Read once the unconverted list is worked, before validating, to check what the import converted without reporting it.
---

# Check what came through, not just what did not

These convert silently:

- **Test case variables.** A variable its suite binds to a data column reads
  the CSV variable of that column; every other variable keeps the default
  value of the test case. A variable whose default was empty starts as
  `null`: check it is set before it is used.
- **Waits.** A Katalon wait becomes a Playwright wait with the same timeout,
  and each spec allows four minutes, since Katalon has no time limit per test
  case. A test case that ran for minutes in Katalon will run as long here:
  under load, that is the response time you will measure.
- **Alerts.** A test case accepting an alert gets a dialog handler accepting
  every dialog of the page.
- **Profiles.** Only the values of the profile the import converts with are
  imported: the default one, or the one `profile` names. If the suite ran on
  another profile, its values are to be set by hand.
- **Reporting calls.** A console print, a call on a logger, a `KeywordUtil`
  log or status mark (`logInfo`, `markPassed`, `markWarning`), a `comment`, a
  screenshot, a `highlightElement`, a `printStackTrace`, the Katalon helper's
  telemetry and an extent-report status are dropped without a mark: they never
  reach `unconverted`, and there is nothing to delete.
