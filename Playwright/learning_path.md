# Playwright JS/TS Roadmap: 5-Year QA to Senior SDET

Topics are in learning order. Each one builds on the ones before it. Priority tags: 🔴 Must Know, 🟡 Important, 🟣 Advanced.

---

## Phase 1: Foundations

### 1. JavaScript / TypeScript fundamentals for Playwright 🔴
- **Learn:** `async/await` and Promises (including `Promise.all` and unhandled rejections), closures, destructuring, spread/rest, ES modules vs CommonJS, array methods (`map`, `filter`, `find`), optional chaining, error handling. TypeScript basics: types, interfaces, enums, generics (light), `tsconfig.json`.
- **Why it matters:** Most flaky tests I see in reviews are missing `await`s or misunderstood async flow, not Playwright problems.
- **Example:** `const [response] = await Promise.all([page.waitForResponse('**/api/cart'), page.getByRole('button', { name: 'Add' }).click()]);`
- **Mistakes / best practices:** Forgetting `await`, using `forEach` with async callbacks (use `for...of`), using `any` everywhere in TS. Turn on `strict`.
- **Interview:** Difference between `Promise.all` and `Promise.allSettled`? What happens if you forget `await` on `expect`? `interface` vs `type`?

### 2. Playwright fundamentals 🔴
- **Learn:** Architecture (client → WebSocket/CDP-style protocol → browser, vs Selenium's WebDriver HTTP), installation, project structure, running tests, codegen, UI mode, bundled browsers.
- **Why it matters:** Understanding the architecture explains the speed, auto-waiting, and reliability, and it's a standard interview opener.
- **Example:** `npm init playwright@latest`, then `npx playwright test --ui`.
- **Mistakes / best practices:** Treating codegen output as final code. Use it to discover locators, then refactor.
- **Interview:** Why is Playwright faster and less flaky than Selenium? What is the Playwright Test runner vs the library?

---

## Phase 2: Core Automation Skills

### 3. Locators and element interactions 🔴
- **Learn:** `getByRole`, `getByLabel`, `getByText`, `getByTestId`, `getByPlaceholder`; CSS/XPath as a last resort; chaining, filtering (`filter({ hasText })`, `has`), `nth`, `locator.all()`; strictness; click/fill/check/selectOption/hover/drag/keyboard; shadow DOM; iframes (`frameLocator`).
- **Why it matters:** Locator quality determines maintenance cost across the whole suite.
- **Example:** `page.getByRole('row', { name: 'Order #123' }).getByRole('button', { name: 'Cancel' })`
- **Mistakes / best practices:** Brittle XPath chains, index-based selection, using `fill` where `pressSequentially` is needed (e.g. autocomplete). Locators are lazy and re-resolve on every action.
- **Interview:** What is a strict mode violation? `locator` vs `ElementHandle`? How do you handle iframes and shadow DOM?

### 4. Assertions and auto-waiting 🔴
- **Learn:** Actionability checks (visible, stable, enabled, receives events), web-first assertions (`toBeVisible`, `toHaveText`, `toHaveURL`), `expect.poll`, `expect.soft`, `toPass`, timeouts (test vs expect vs action), generic vs web-first assertions.
- **Why it matters:** This is where Playwright differs most from Selenium, and the biggest source of flakiness if misunderstood.
- **Example:** `await expect(page.getByRole('alert')).toHaveText(/saved/i);` (retries) vs `expect(await el.textContent()).toBe(...)` (does not retry).
- **Mistakes / best practices:** `waitForTimeout`, asserting on a snapshot value instead of the locator.
- **Interview:** How does auto-waiting work internally? What's the difference between `expect(locator)` and `expect(value)`?

### 5. Browser, Context, and Page management 🔴
- **Learn:** Browser → BrowserContext → Page hierarchy, context isolation, multiple pages/tabs/popups, multi-user scenarios, emulation (viewport, geolocation, locale, permissions, timezone), `storageState`.
- **Why it matters:** Contexts are what make fast, isolated tests and multi-user workflows possible without launching multiple browsers.
- **Example:** Two contexts in one test: an admin approves what a customer submitted.
- **Mistakes / best practices:** Sharing state between tests via one page, not closing manually created contexts.
- **Interview:** Why are contexts cheaper than browsers? How do you test a chat between two users?

---

## Phase 3: Test Runner and Framework Building Blocks

### 6. Test runner and configuration 🔴
- **Learn:** `playwright.config.ts`: projects, `use`, `retries`, `workers`, `timeout`, `expect.timeout`, `reporter`, `webServer`, `globalSetup`/`globalTeardown`, tags/grep, annotations (`skip`, `fixme`, `slow`), env-based config, `test.step`.
- **Why it matters:** Config is the control panel of your framework: environments, browsers, and CI behavior.
- **Mistakes / best practices:** Retries masking real flakiness, hardcoded URLs, one giant config with no env separation.
- **Interview:** How do you run tests against multiple environments? How do you run only smoke tests?

### 7. Hooks, fixtures, and test isolation 🔴
- **Learn:** `beforeEach`/`afterEach`/`beforeAll`/`afterAll`, built-in fixtures, custom fixtures with `test.extend`, fixture scope (test vs worker), auto fixtures, dependency between fixtures, `test.describe.configure`, serial vs parallel.
- **Why it matters:** Fixtures are Playwright's replacement for most hook-heavy and base-class designs. This is a major senior-level differentiator.
- **Example:** A `loggedInPage` fixture that provisions a user via API and tears it down.
- **Mistakes / best practices:** Dependent tests, shared mutable data, overusing `beforeAll` with UI actions.
- **Interview:** Fixtures vs hooks? What's worker scope? How would you design test data setup/teardown?

### 8. Page Object Model and framework design 🔴
- **Learn:** POM with Playwright (locators as properties, actions as methods), component objects, fixtures-injected page objects, composition over inheritance, when POM is overkill.
- **Why it matters:** It keeps UI changes in one place and keeps tests readable.
- **Mistakes / best practices:** Assertions buried in page objects, god-classes, base-page inheritance chains, wrapping every Playwright method.
- **Interview:** POM vs fixtures vs Screenplay? Should page objects contain assertions?

---

## Phase 4: Beyond the UI

### 9. API testing with Playwright 🔴
- **Learn:** `request` fixture, `APIRequestContext`, GET/POST/PUT/DELETE, headers, auth tokens, schema/status/body validation, mixing API setup with UI verification, typed responses.
- **Why it matters:** API setup and teardown make UI tests faster and more stable.
- **Example:** Create an order via API, then verify it in the UI.
- **Interview:** When do you use API vs UI for test setup? How do you validate response schemas?

### 10. Authentication and session management 🔴
- **Learn:** `storageState`, setup projects and dependencies, per-worker accounts, token-based and OAuth/SSO strategies, MFA workarounds, role-based test users.
- **Why it matters:** Logging in through the UI before every test is the most common waste of time in suites.
- **Mistakes / best practices:** Committing state files with secrets, a single shared user in parallel runs.
- **Interview:** How do you handle login for 500 tests across 3 roles?

### 11. Network interception and mocking 🟡
- **Learn:** `page.route`, `route.fulfill/continue/abort/fetch`, `waitForResponse/Request`, HAR record/replay, simulating 500s, slow networks, offline mode.
- **Why it matters:** It lets you test error states and edge cases that are hard to trigger for real.
- **Interview:** When should you mock and when not? How do you assert an API was called with a specific payload?

### 12. File upload/download and browser dialogs 🟡
- **Learn:** `setInputFiles`, `waitForEvent('download')`, file chooser, `page.on('dialog')`, popups, clipboard, permissions.
- **Mistakes / best practices:** Registering the event listener after the action that triggers it.
- **Interview:** Why must `waitForEvent` be set up before the click?

---

## Phase 5: Scale, Debugging, and CI

### 13. Parallel execution and sharding 🟡
- **Learn:** Workers, `fullyParallel`, file- vs test-level parallelism, `--shard`, merging blob reports, designing tests for parallel safety.
- **Interview:** How do you cut a 2-hour suite to 20 minutes? What breaks when you parallelize?

### 14. Debugging, tracing, screenshots, and reporting 🔴
- **Learn:** Trace Viewer, `--debug`, Inspector, UI mode, `page.pause`, video/screenshot config, HTML reporter, Allure, custom reporters, flaky-test triage.
- **Why it matters:** Debugging speed is a core senior skill.
- **Mistakes / best practices:** Tracing `on` for everything (use `on-first-retry`), ignoring flaky tests instead of root-causing.
- **Interview:** Walk me through debugging a test that passes locally but fails in CI.

### 15. CI/CD integration (GitHub Actions, Jenkins, etc.) 🔴
- **Learn:** Docker image (`mcr.microsoft.com/playwright`), headless execution, caching, artifacts, sharded matrix jobs, secrets, PR gating, scheduled runs, Slack/Teams notifications.
- **Interview:** How would you structure a PR pipeline vs a nightly pipeline?

---

## Phase 6: Senior-Level Engineering

### 16. Advanced TypeScript for frameworks 🟡
- **Learn:** Generics, utility types (`Partial`, `Pick`, `Omit`), type guards, declaration merging, typed fixtures, `zod`-style runtime validation, path aliases, enums vs union types, builders/factories.
- **Interview:** How do you type a custom fixture set? How would you model API response types?

### 17. Framework architecture and scalability 🟣
- **Learn:** Folder structure, layering (tests / pages / fixtures / api / utils / data), config management, logging, custom matchers, lint/prettier/husky, naming conventions, monorepo considerations, test tagging strategy.
- **Mistakes / best practices:** Overengineering abstractions before they're needed.
- **Interview:** Design a framework from scratch for a team of 8. What are your layers and why?

### 18. Database integration and test data management 🟡
- **Learn:** DB access from tests (`pg`, `mysql2`, Prisma), seeding/cleanup, factories (e.g. `@faker-js/faker`), data isolation per worker, API vs DB seeding trade-offs.
- **Interview:** How do you guarantee test data independence in parallel runs?

### 19. Cross-browser and cross-platform testing 🟡
- **Learn:** Projects for Chromium/Firefox/WebKit, device emulation, mobile viewports, visual comparison (`toHaveScreenshot`), OS differences, accessibility checks (axe).
- **Interview:** WebKit on Linux isn't real Safari. How do you handle that gap?

### 20. Advanced strategies and real-world scenarios 🟣
- **Learn:** Flaky test management, test pyramid decisions, component testing, visual regression, multi-tab and multi-user flows, WebSockets, canvas/maps, date/time mocking (`page.clock`), retry policy, test impact analysis, migrating from Selenium.
- **Interview:** Your suite is 8% flaky. What's your plan?

### 21. Playwright interview preparation 🔴
- **Learn:** Consolidated question bank, mock senior interview, live-coding drills, framework design whiteboarding, Selenium vs Playwright comparison, behavioral questions for SDET roles.

---

## Cross-Cutting Principles (apply to every topic)
| Principle | Rule |
|---|---|
| Locators | Role/label/test-id first; CSS/XPath last |
| Waiting | Rely on auto-waiting and web-first assertions; no `waitForTimeout` |
| Isolation | Every test independent, own data, own context |
| Setup | API/fixtures for setup, UI only for what's under test |
| Abstractions | Add them when duplication hurts, not before |

---

## How We'll Proceed
Send me a topic by name or number (e.g. **"Topic 4: Assertions and auto-waiting"**). Since you're already experienced, I'd suggest this order:

1. **Topics 1-2** quickly (JS/TS async gaps, Playwright architecture), or skip straight to 3 if you're comfortable.
2. **Topics 3-5**, the core mental model.
3. **Topics 6-8**, where framework design starts.

Or say **NEXT TOPIC** and I'll begin with Topic 1. If you'd like a quick diagnostic first, I can run a short JS/TS async quiz to decide how much time to spend there.
