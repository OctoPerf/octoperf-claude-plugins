---
name: octoperf-katalon-migration/references/unconverted-test-objects
description: Read when the unconverted list reports a DYNAMIC_TEST_OBJECT, MISSING_TEST_OBJECT, BROWSER_KEYWORD, FRAME_ELEMENT or BROWSER_ONLY_STEP entry, to write the element or its Playwright equivalent by hand, or delete the step.
---

# Unconverted test objects

## `DYNAMIC_TEST_OBJECT`, `MISSING_TEST_OBJECT` — write the element by hand

The test object is built while the script runs in a way the route cannot
follow, or its id is not in the Object Repository. On the Web UI route a
test object held in a variable, built with `new TestObject` and
`addProperty`, changed with `modifyObjectProperty`, or found with
`findWebElement` converts, when its selector is an XPath, a CSS selector,
an id, a tag, a class name, a text, an attribute or `By.name`, compared with
`equals`. What comes through is the rest: another selector kind or condition,
`setSelectorMethod`, an id computed from a variable. Open the test case, find
which element or request it meant, and write it: a Playwright locator in the
spec, the request in the HTTP Virtual User.

## `BROWSER_KEYWORD`, `FRAME_ELEMENT` — write the Playwright equivalent

A WebUI keyword the route does not translate: write its Playwright
equivalent in place of the comment. An element inside a frame is reached
through `page.frameLocator('<frame selector>')`, which the route does not
guess.

## `BROWSER_ONLY_STEP` — delete it

A WebUI call inside a Web Service test case. Under load the HTTP traffic is
what matters; the browser step does not belong in an HTTP Virtual User.
