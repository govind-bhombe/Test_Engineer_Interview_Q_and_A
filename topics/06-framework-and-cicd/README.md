# Framework Design and CI/CD

## Framework architecture

### How would you design a Java automation framework from scratch?
Start from critical user journeys and delivery constraints, then build a small vertical slice before generalizing. Separate test intent, page/service clients, driver/client lifecycle, configuration, test data, assertions, reporting, and CI integration. Provide explicit failure diagnostics, isolated tests, stable selectors/contracts, and a documented command to run locally and in CI.

### What are the key components of a scalable framework?
Reliable test discovery/execution; isolated browser/API clients; reusable domain-level actions; environment configuration; test-data creation/cleanup; useful logs, screenshots, and reports; parallel-safe state; dependency/version management; and CI feedback. A framework is valuable when it reduces repeated effort without hiding what each test actually verifies.

### Explain a framework you have worked on.
Use a truthful structure: “In [product/domain], our suite used [language/runner/tools]. I owned [specific components]. Tests were organized by [feature/domain], with [page/service abstraction] and [data strategy]. CI ran [trigger/scope] and published [artifacts]. One challenge was [real issue]; I changed [specific action], and the result was [verifiable outcome].” Replace every bracket with your own experience.

### What patterns have you used?
Page Object/Screenplay can model UI behavior; Factory selects browser/client implementations; Builder creates readable test data or requests; Strategy selects environment-specific behavior; dependency injection supplies scoped dependencies. Singleton is sometimes used for immutable configuration, but a global singleton WebDriver is unsafe for parallel tests; prefer per-test driver lifecycle.

### POM versus Page Factory?
Page Object Model is an architectural pattern: encapsulate page locators and user-level actions behind a page API. PageFactory is a Selenium helper that decorates fields and can lazily locate elements; it is one implementation choice, not a competing design pattern. A POM can use `By` locators and explicit waits without PageFactory, which often makes timing and re-location more explicit.

### How would you model 100 pages?
Do not create a class mechanically for every URL. Model distinct pages or meaningful page regions/components with clear responsibilities; share reusable components such as navigation or dialogs by composition. Keep test assertions about business outcomes in tests, not in generic page plumbing.

### How do you keep a framework maintainable?
Use small domain-level helpers, consistent naming, code review, static analysis, and tests for framework utilities. Avoid giant base classes, duplicated wait logic, brittle test-to-test dependencies, and abstraction that hides the actual user action.

### Would you add custom annotations?
Only when repeated metadata or lifecycle behavior has a clear use case that standard runner features do not cover. Define runtime retention/target deliberately, document how the runner interprets it, and test the extension; avoid annotations that hide critical test behavior.

### How do you manage test data?
Use deterministic factories/builders for simple data, version-controlled non-sensitive fixtures for stable cases, and API/setup helpers for disposable unique entities. Keep secrets in a managed secret store, isolate parallel data, and define cleanup/retention. Use Excel/CSV/JSON only where the data format benefits reviewers or non-developers.

### How do you manage configuration files?
Keep defaults and non-secret settings in typed configuration, choose environment values through explicit run parameters, validate required settings at startup, and fail clearly for missing or invalid values. Never commit credentials; use CI secret management and redact sensitive fields from logs.

### What is an object repository?
An object repository stores UI locators outside test logic, commonly in properties/YAML/JSON. Centralization can help, but a huge untyped locator file is hard to maintain; page/component objects with named locators and reviewable changes are often clearer. Do not put secret data in the repository.

### How do you support parallel and cross-browser execution?
Pass browser/environment configuration into a factory and create one isolated driver per test. Keep test data, screenshots, logs, and reports unique/thread-safe; avoid static mutable state. Run a small representative browser matrix on every change and a broader suite on an appropriate schedule.

### How would you build a plugin-based execution architecture?
Define narrow interfaces for extension points—test discovery, browser providers, reporting, and data providers—with explicit lifecycle and configuration contracts. Register implementations through the framework/runtime's service mechanism, validate compatibility at startup, and test plugins independently. Add this only if multiple real implementations justify the extra complexity.

### Data-driven versus BDD?
Data-driven tests efficiently cover many input combinations using one behavior. BDD expresses shared examples in domain language for collaboration and acceptance criteria. They can coexist; neither format should turn one test into a long opaque list of cases.

### POM versus Screenplay?
POM groups locators and actions by page/component and is straightforward for many UI suites. Screenplay models actors, abilities, tasks, and questions, which can improve reuse across workflows but adds concepts. Choose based on team scale and domain complexity, not trend.

### How do you use mocks and stubs?
A stub returns controlled data; a mock also verifies interactions. Use them at boundaries to isolate error paths or unstable dependencies, but retain integration/contract coverage against real services so mocks do not validate an incorrect assumption. WireMock can simulate HTTP services; Mockito is commonly used for in-process dependencies.

### What belongs in a test pyramid?
Many focused unit/component checks, a useful layer of service/API/integration tests, and a smaller number of critical UI end-to-end flows. The right distribution follows architecture and risk; the objective is fast, diagnostic feedback rather than a fixed percentage.

## CI/CD and quality

### Describe a CI pipeline for automation.
A typical flow checks out code, resolves pinned dependencies, validates/compiles, deploys or selects an environment, runs smoke or targeted tests, and publishes reports/logs/screenshots. Run broader regression on a schedule or release trigger; make failure ownership and artifact retention clear.

### How do you integrate with Jenkins?
Use a Pipeline/Jenkinsfile to define triggers, parameters, stages, credentials binding, test command, timeouts, and artifact publication. Parameterize browser/environment without embedding secrets; use ephemeral or isolated workers where possible. Report test failures distinctly from infrastructure failures.

### A test passes locally but fails in CI. How do you debug?
Compare browser/driver, OS, dependencies, locale/time zone, viewport, network, secrets, and test data; reproduce with the same container/image and command. Inspect CI logs, screenshots, video/network traces where available, and failure timing. Fix the root cause—such as shared state or missing wait—rather than weakening assertions.

### How do you debug intermittent failures?
Classify failures by test, environment, timing, and shared dependency; inspect artifacts and repeat under controlled conditions. Check race conditions, data collisions, async readiness, environment instability, and order dependence. Quarantine only with an owner and expiry, then track the fix; retries alone do not solve flakiness.

### The suite is slow. What do you do?
Measure stage/test durations first. Remove redundant setup, shift checks to faster layers where valid, parallelize only isolated work, reuse expensive immutable setup safely, and reduce unnecessary browser/session startup. Keep diagnostics and coverage of high-risk flows; don't optimize by deleting valuable assertions blindly.

### How do you capture logs and screenshots?
Attach test-scoped browser/API logs and screenshots on failure, include run/build/test identifiers, and publish artifacts with controlled retention. Redact tokens, passwords, personal information, and sensitive response bodies. Ensure each parallel test writes to its own destination.

### What reporting tools have you used?
Answer with tools you actually used. A good report links each result to test/build/environment, separates failures from skips/retries, provides enough artifacts to diagnose, and summarizes risk for stakeholders. Examples in the ecosystem include Allure and ExtentReports.

### How do you measure coverage and quality?
Map requirements/risk to tests and results with traceability, but distinguish requirement coverage from code coverage. Track useful measures such as critical-flow coverage, escaped defect themes, time-to-feedback, flaky rate, and failure diagnosis time; interpret trends with context, not as individual performance targets.

### How do you report to a QA manager or stakeholders?
Summarize scope tested, build/environment, pass/fail/block status, key defects, coverage gaps, and residual release risks in plain language. Provide evidence and a recommendation, not just a pass percentage; call out what was not tested.

### How do you version and share reusable modules?
Keep test code and framework changes in version control with review and meaningful history. Share stable reusable code through a versioned package/module with a compatibility policy; avoid copying utilities between repositories. Use branching/PR practices agreed by the team.

### How would you support multiple languages or platforms?
Separate shared test intent and service contracts from platform-specific drivers, locators, and setup. Reuse API/domain-level tests where behavior is shared, then maintain focused platform adapters and a risk-based device/browser matrix. Do not force different platforms into a lowest-common-denominator abstraction that obscures their unique behavior.

### How do you handle a shared utility change that breaks tests?
Identify the changed contract and affected callers, reproduce a representative failure, inspect the diff, and add or update focused tests for the utility behavior. Coordinate with the author, fix or roll forward the change, then run impacted tests and the broader suite; do not make unrelated assertions weaker.
