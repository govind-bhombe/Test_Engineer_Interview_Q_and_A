# Playwright

The original Playwright section was empty. These Java-oriented answers provide a starting point; adapt examples to the Playwright language and version used by the target role.

### What is Playwright, and how does it differ from Selenium?
Both automate browsers. Playwright provides browser-context isolation, auto-waiting locators, and integrated tracing/network/download tooling; Selenium has a broader ecosystem and WebDriver/Grid compatibility. Choose based on browser/platform needs, team skills, infrastructure, and existing investment.

### How does Playwright auto-waiting work?
Locator actions wait for relevant actionability conditions and web-first assertions retry until success or timeout. This reduces many timing races, but it does not remove the need to wait for application-specific state or to use meaningful assertions.

### What is a locator? Which locators do you prefer?
A locator describes how to find an element and is re-evaluated for actions. Prefer role/name, label, placeholder, or stable test ID because they reflect user semantics or an explicit test contract. Avoid brittle CSS/XPath tied to layout.

### What is a `BrowserContext`?
A context is an isolated browser session with its own cookies, storage, and permissions. Create one per test or scenario to prevent state leakage; a browser process may be shared safely when contexts are isolated and runner lifecycle supports it.

### How do you run tests in parallel?
Use the runner's worker/parallel configuration and ensure each test has isolated context, data, and output paths. Avoid shared mutable singletons and shared accounts/resources; tune worker count to environment capacity to prevent overloaded services from creating artificial failures.

### How do you debug failures?
Use Playwright traces, screenshots, video where configured, console/network logs, and test output. Reproduce in the same browser/version/environment, identify whether failure is app behavior, selector/actionability, test data, or infrastructure, and fix the root cause.

### How do you handle downloads and uploads?
For upload, set the file on the file chooser/input using the supported API. For download, register the download wait before triggering the action, save it to a test-specific path, and validate contents. Clean up files and avoid sharing directories across workers.

### How do you test APIs with Playwright?
Use the API request client/context to send requests and assert status, headers, and body. Reuse API setup for browser tests only when it is safe and does not bypass the behavior under test; keep auth/test data isolated.

### How do you reduce flaky Playwright tests?
Use stable semantic locators, web-first assertions, deterministic test data, isolated browser contexts, and explicit waits for business state. Avoid fixed sleeps and broad retries; inspect trace evidence and classify environment versus product failures.

### How do you migrate from Selenium?
Start with a representative low-risk suite, map runner/reporting/data setup, and compare browser support and CI constraints. Migrate incrementally behind a clear ownership plan; do not rewrite stable coverage solely for a newer tool.

### What is fixture-driven testing?
Fixtures create and dispose test-scoped resources such as browser contexts, clients, and test data. They clarify lifecycle and reduce duplication; keep fixtures focused and ensure cleanup runs even on failure.
