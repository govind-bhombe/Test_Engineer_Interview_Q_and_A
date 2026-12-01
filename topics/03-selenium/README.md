# Selenium and Browser Automation

## WebDriver fundamentals

### `findElement()` versus `findElements()`?
`findElement()` returns the first match and throws `NoSuchElementException` when none exists; it does not fail merely because multiple elements match. `findElements()` returns all matches, or an empty list. Use a count/uniqueness assertion when the page contract requires exactly one match.

### What are locator strategies, and which is most reliable?
Prefer stable unique application attributes such as a test ID or ID, then a stable name/CSS selector. XPath is useful for relationships or text-based lookup but can become brittle if tied to layout. There is no universal speed/reliability ranking: choose a unique, semantic locator and ask developers for stable test hooks when needed.

### XPath versus CSS selectors?
Both locate DOM elements. CSS is concise for attributes, classes, and descendants; XPath can express text matching and traverse to ancestors or siblings. Prefer readable selectors based on stable attributes over long positional expressions.

### How do you handle dynamic elements or changing IDs?
Identify a stable relationship or attribute prefix/suffix, use a test ID where possible, and wait for the user-visible condition that makes the element ready. Avoid arbitrary sleeps and fragile positional selectors; re-locate after DOM replacement.

### `get()`, `navigate().to()`, and `switchTo()`?
`get(url)` and `navigate().to(url)` both navigate to a URL; `navigate()` additionally exposes back, forward, and refresh. `switchTo()` changes browsing context, such as a window, frame, or alert. Navigation completion depends on page-load strategy and does not guarantee all asynchronous application data is ready.

### How do you handle frames?
Switch to a frame by index, name/ID, or its `WebElement`; return one level with `parentFrame()` or to the top page with `defaultContent()`. Wait for the frame and target state, and always make the current frame context explicit.

### How do you handle multiple windows or tabs?
Save the original handle before the action, wait until the handle set changes, then switch to the new handle and verify its title/URL or expected content. Close only the intended child window and switch back to the saved handle; do not rely on set iteration order.

### How do you handle JavaScript alerts and prompts?
Wait until the alert is present, switch to it, read its text, then accept/dismiss it. For a prompt, call `sendKeys()` before accepting. A browser popup implemented as HTML is not a JavaScript alert; locate it as normal DOM content.

### `Actions` class versus direct element methods?
Use `click()` or `sendKeys()` on an element for ordinary interactions. `Actions` supports pointer/keyboard gestures such as hover, drag-and-drop, right-click, and key chords. Prefer the simplest interaction that matches user behavior and verify the resulting UI state.

### How do you select from dropdowns?
Use Selenium's `Select` only for a native `<select>` element (`selectByVisibleText`, value, or index). Custom dropdowns are ordinary DOM components: click, wait for options, choose by stable text/locator, and assert the selected value.

For a text input, `getText()` usually does not return the entered value; read its `value` attribute with `getAttribute("value")` and assert the expected content.

### How do you automate calendars and autocomplete?
For a calendar, use the date input if supported; otherwise navigate month/year deterministically and select the target date, including month boundaries and disabled dates. For autocomplete, type a distinct prefix, wait for matching suggestions, select the intended result, and assert the committed value.

### How do you automate file upload and downloaded-file validation?
For a file input, send the absolute file path to `input[type=file]`; avoid OS-level dialogs when possible. For downloads, configure a dedicated directory, wait for download completion, validate filename/content and cleanup, and avoid fixed sleeps or shared directories in parallel runs.

### How do you capture screenshots for failures?
Capture from the failing test's driver in the test listener/extension, store with test name and run identifier, and attach it to the report along with logs. Ensure each parallel test writes to a unique path and that screenshots do not expose credentials or personal data.

```java
File source = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
Path target = Paths.get("artifacts", testId + ".png");
Files.createDirectories(target.getParent());
Files.copy(source.toPath(), target, StandardCopyOption.REPLACE_EXISTING);
```
In a real listener, generate a unique `testId`, handle I/O errors through the runner's failure-reporting path, and attach the saved artifact to the test result.

### What does “element click intercepted” mean?
Another element, overlay, or animation received the click. Wait for the overlay to disappear and the target to be clickable, scroll it into view if appropriate, and verify layout/state. Do not mask the problem by routinely forcing JavaScript clicks, which can bypass real user behavior.

### How do you handle `StaleElementReferenceException`?
The element reference belongs to a DOM that has changed. Re-find by locator after the update and wait for a stable condition. Retry only a bounded, idempotent interaction and capture evidence; do not broadly retry every exception.

### Common Selenium exceptions?
`NoSuchElementException` often indicates a wrong locator/context or timing; `TimeoutException` indicates a condition did not become true; `StaleElementReferenceException` means DOM replacement; `ElementClickInterceptedException` means another element received the click; `NoSuchFrameException`/`NoSuchWindowException` mean invalid context. Diagnose the cause rather than adding a global delay.

## Synchronization and browser configuration

### Implicit, explicit, and fluent waits?
Implicit wait applies to element lookup globally; explicit wait polls for a specific condition; `FluentWait` customizes timeout, polling interval, and ignored exceptions. Prefer explicit waits with clear conditions and avoid mixing implicit and explicit waits because their timeouts can compound unpredictably.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement button = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("submit")));
button.click();
```

### How do you handle synchronization issues?
Wait for the state needed by the next action—visibility, clickability, URL/title change, disappearance of a loader, or application-specific readiness. Use a bounded timeout with diagnostic messages; treat a timeout as a meaningful failure rather than increasing it without investigation.

### How do you run headless?
Configure the browser's supported headless option through `ChromeOptions` or `FirefoxOptions`, then run the same assertions. Validate viewport, fonts, downloads, and browser version in CI because headless behavior can differ from a headed environment.

### How do you accept test-environment SSL certificates?
Configure the browser options with `setAcceptInsecureCerts(true)` only for an approved test environment. This bypasses browser trust warnings; it does not validate certificate correctness and should not be used to hide a production certificate defect.

### What is `DesiredCapabilities`?
It is a legacy capability configuration approach. With modern Selenium, use browser-specific `Options` (such as `ChromeOptions`) and capabilities supported by the remote Grid; keep browser configuration centralized and version-compatible.

### How do you run tests on remote machines?
Start or use a Selenium Grid/cloud endpoint, create a `RemoteWebDriver` with the endpoint and browser `Options`, and pass only supported capabilities. Keep browser/driver versions compatible, isolate test data, and collect node/browser logs and artifacts for failed runs.

### How do you execute cross-browser tests?
Parameterize browser and environment configuration at the test-run boundary, create a fresh driver per test/thread, and run a risk-based browser matrix. Avoid multiplying every test across every browser if a smaller representative suite plus targeted compatibility coverage gives better signal.

## Selenium scenario answers

### Login button is enabled only after an API call. How do you test it?
Wait for the UI's enabled state (or a user-visible readiness state), then click and assert the resulting behavior. If the API is in scope, verify the request/response separately at API or network level; avoid coupling a UI test to internal implementation unless the contract requires it.

### How would you automate login?
Use dedicated non-production test accounts and secret-managed credentials, enter valid/invalid inputs, submit, and assert navigation and authenticated state. Cover lockout, error messaging, session/logout, and security-sensitive behavior without logging credentials or hard-coding secrets.

### How would you verify a registration email?
Use a controlled test mailbox or email-capture service in a non-production environment, correlate messages using a unique run/user identifier, and validate recipient, subject, and relevant link/content. Do not depend on a real user's inbox or arbitrary delivery sleeps.

### How would you verify a downloaded file?
Trigger the download, wait for the expected file to appear and finish writing, then parse the file and assert key values/format. Use a per-test temporary directory, handle cleanup, and test download errors/permissions separately.

### How would you verify color, font, and element position?
Inspect computed style or layout metrics only when they represent a documented requirement, and use tolerances for responsive/rendering variation. For visual regressions, use baseline image comparison with controlled browser, viewport, fonts, and masking of dynamic regions.

### How do you scroll to and verify a footer?
Prefer normal document scrolling or scroll the footer into view when needed; wait for its visibility and assert expected content. If lazy-loaded content or infinite scrolling is involved, verify the actual trigger and termination condition instead of scrolling a fixed number of times.

### How do you test broken links?
Collect same-origin links, normalize URLs, and validate status/redirect outcomes via an HTTP client with timeouts and sensible rate limits. Exclude expected external redirects or auth-protected routes, and distinguish transient/network errors from actual broken links; a browser click alone is slow and can have side effects.

### Can CAPTCHA or OTP be automated?
Do not attempt to bypass production anti-abuse controls. For authorized test environments, use a documented test hook or provider sandbox; OTP can be tested using a controlled test channel/secret. Keep production security behavior intact.

### How would you test legacy software or an unfinished feature?
Understand key user flows, dependencies, and known risks first; establish a small smoke/regression baseline and add characterization tests around behavior before refactoring. For unfinished work, review acceptance criteria and API/UI contracts early, automate stable slices, and track blocked assumptions rather than asserting unstable details.
