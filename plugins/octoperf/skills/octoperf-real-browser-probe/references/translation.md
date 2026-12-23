---
name: octoperf-real-browser-probe/references/translation
description: Read when a JMeter VU must be translated into a Playwright spec, to see the translation rule of each JMeter element, the config-less project layout, and how to capture the journey with playwright codegen instead.
---

# 2. Direct translation (JMeter → Playwright spec)

Walk the JMeter action tree and emit one Playwright statement per
action. Translation rules:

| JMeter element                                | Playwright equivalent                                                      |
|-----------------------------------------------|----------------------------------------------------------------------------|
| `HttpRequestAction` GET                       | `await page.goto(url)`                                                     |
| `HttpRequestAction` POST (form-urlencoded)    | `page.fill('input[name="x"]', value)` + `page.click('input[type=submit]')` |
| `HttpRequestAction` POST (JSON / multipart)   | `page.evaluate(() => fetch(...))` OR rebuild via real DOM interactions     |
| `${variable}` (JMeter CSV/Counter/Random)     | JS variable, `process.env.X`, or Playwright fixture                        |
| `ResponseAssertion` (BODY contains/not)       | `await expect(page.locator('body')).toContainText(...)`                    |
| `ThinktimeConstant`                           | `await page.waitForTimeout(ms)` (use sparingly)                            |
| `JSESSIONID` correlation rule                 | **Delete** — the browser handles cookies natively                          |
| Stripes `_sourcePage` / `__fp` correlation    | **Delete** — the browser submits the live form                             |
| `__VIEWSTATE` correlation                     | **Delete** — same                                                          |
| `LoopContainerAction` (N iterations)          | `for (let i = 0; i < N; i++) { ... }`                                      |
| `IfContainerAction` (condition)               | `if (cond) { ... }`                                                        |

**Most correlation rules become noise** in the Playwright translation
— the real browser submits the live form, sends the real cookies, and
echoes the real hidden inputs. Strip them. Keep only correlations that
extract a value the *user* visibly types (rare).

Minimal Playwright project layout — **keep it config-less**:

```
playwright-probe/
├── package.json
└── tests/
    └── user-journey.spec.ts
```

Why no `playwright.config.ts`? OctoPerf's importer treats every `.ts` /
`.js` file as a `PlaywrightSpecAction`, **including the config file**.
The engine then invokes the config as a test sampler at run time —
which fails (no `test()` defined) and inflates the failure count.

Disabling the config-as-spec (via `patch_virtual_user`,
`/children/<i>/enabled = false`) is a workaround, but it has a
second-order consequence: the config file is no longer written to
disk at run time → `use.baseURL` is lost → `page.goto('/')` becomes
`Cannot navigate to invalid URL`. The cleanest fix is to **skip the
config entirely** and put what you need in the spec:

- Use **absolute URLs** everywhere: `page.goto('https://target/path')`, never `page.goto('/path')`.
- Set headless / timeouts via `test.use({ ... })` at the top of the spec, not via `playwright.config.ts`.

Example spec (translated from a JMeter VU of the OctoPet demo shop):

```ts
import { test, expect } from '@playwright/test';

test('octopet browse + login probe', async ({ page }) => {
  const username = process.env.OCTOPET_USER ?? 'user1';
  const password = process.env.OCTOPET_PASSWORD ?? 'pass';

  await page.goto('https://pet.octoperf.com/fixed/app/');
  await page.getByRole('navigation', { name: 'Main' })
    .getByRole('link', { name: 'Fish', exact: true }).click();
  await page.getByRole('link', { name: 'Angelfish' }).click();
  await page.getByRole('radio', { name: /Small.*Item EST-2\b/ }).check();
  await page.getByRole('button', { name: 'Add to Bag' }).click();

  await page.getByRole('link', { name: 'Check Out' }).first().click();
  await page.getByLabel('Username').fill(username);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Sign in' }).click();

  await expect(page.getByRole('heading', { name: 'Checkout' })).toBeVisible();
});
```

Drop the spec under `tests/`. Skip `playwright.config.ts` (see the
config-less layout note above) — put any per-test config via
`test.use({ headless: true, ... })` inside the spec itself.

# 2-bis. Codegen capture (alternative)

When direct translation would be brittle (heavy SPA, OAuth popup,
custom report item), capture the journey live with Playwright codegen:

```sh
npx playwright codegen https://target-url.com
```

The user performs the journey in the launched browser; codegen emits
the corresponding spec file. Save it under `tests/user-journey.spec.ts`
in the project layout above. **Do not** edit the codegen output to
re-add correlations or cookies — the browser handles them natively.

Codegen output may include brittle selectors (`xpath=...`,
auto-generated names); review and replace with stable selectors
(`data-testid`, `role=`) before committing.
