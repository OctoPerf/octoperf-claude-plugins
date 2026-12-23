---
name: octoperf-katalon-migration/references/unconverted-code
description: Read when the unconverted list reports a GROOVY_CODE, ASSERTION, XPATH_CHECK, DYNAMIC_JSON_PATH, RESPONSE_PARSING or CONTROL_FLOW entry, to rewrite the script, the check or the control flow the importer could not convert.
---

# Unconverted code

## `GROOVY_CODE` — read it before rewriting it

A statement the route does not convert. It is by far the most frequent kind,
and most of it is not worth converting:

- **Listener lines repeated in every test case** — `println` or
  `KeywordUtil.logInfo` of `testCaseContext.getTestCaseId()` or
  `getTestCaseStatus()`, Jira or BrowserStack reporting, `DriverFactory`
  other than `getWebDriver()`, `ChromeOptions`, `RunConfiguration` — are the
  functional suite's own tooling. Delete them: OctoPerf starts and configures the browser itself,
  and reports every run. The reporting calls among them (`println`, the
  `KeywordUtil` logs) never come through at all: the import drops them, see
  section 4. Delete only what comes through as a `GROOVY_CODE` entry.
- **Selenium on the Katalon driver** converts on the Web UI route when it
  finds an element by XPath, CSS, id, tag or class name and clicks it, types
  into it, clears it or reads it, or when the driver opens a URL or quits.
  What still comes through — another `By` kind (`By.name`, `By.linkText`),
  `navigate()`, `switchTo()`, `Actions`, a `JavascriptExecutor` — gets its
  Playwright equivalent by hand: `page.locator('[name="q"]')`,
  `page.goBack()`, `page.evaluate(...)`.
- **A helper in plain Groovy** — a date, a random value, a string built
  from parts — is worth rewriting: in TypeScript in a spec, as a variable
  (`create_random_variable`, `create_counter_variable`) or an action in an
  HTTP Virtual User.
- **A data file read with `findTestData('<id>')`**, or with a profile variable
  holding the id, writes the rows of the file into the spec as an array of row
  objects. `getValue`, `getRowNumbers` and `getAllData` read that array and
  convert. A read left unconverted (a computed id, `getObjectValue`, a closure
  of several statements) is rewritten on that array, never by reading the file
  at run time.
- **Code reaching the database, the file system or another service** has no
  place under load: ask the user what it prepared, and prepare it once
  before the test instead.

## `ASSERTION`, `XPATH_CHECK`, `DYNAMIC_JSON_PATH`, `RESPONSE_PARSING` — rebuild the check, keep few

A check the Web Service route could not express as an OctoPerf assertion or
extractor. Rebuild the ones that matter under load — the status of the
response, the one value the next request needs — with an extractor and an
assertion on the HTTP action (`octoperf://schema/vu`). An XPath check on an
XML response becomes a `ResponseAssertion` on `BODY`: `CONTAINS` the expected
element text (`<AddResult>3</AddResult>`), or `MATCHES` a regex for a count;
a JSON path built while the script runs needs its variable part as an
OctoPerf variable; a response parsed by Groovy becomes a regular
expression extractor.

A functional suite checks far more than a load test should: every check
costs CPU on the load generator. Drop checks of labels and layouts.

## `CONTROL_FLOW` — rebuild the logic actions

A condition, a loop or a catch the Web Service route cannot express. Rebuild
it with the logic actions of OctoPerf (`octoperf://schema/vu`). In a spec,
the Web UI route writes `if`, loops, `switch` and `try` as they are, so this
kind only shows on the HTTP side.
