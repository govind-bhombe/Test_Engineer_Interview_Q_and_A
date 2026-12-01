# TestNG

### Why TestNG instead of JUnit?
Both are capable test frameworks. Teams may choose TestNG for its native support for groups, data providers, suite XML, dependencies, and parallel configuration; the right choice is the one that fits the existing stack and team. Explain the version and features actually used in your project.

### What is the TestNG annotation order?
At a high level: `@BeforeSuite`, `@BeforeTest`, `@BeforeClass`, `@BeforeMethod`, `@Test`, then matching after annotations in reverse scope: `@AfterMethod`, `@AfterClass`, `@AfterTest`, `@AfterSuite`. `@BeforeGroups`/`@AfterGroups` run around tests in the named groups. Inherited configuration methods and suite setup can affect observed order, so verify with a small example rather than relying on memory.

### `@BeforeTest` versus `@BeforeClass`?
`@BeforeTest` runs before test methods under a `<test>` element in `testng.xml`; `@BeforeClass` runs once before methods in that Java class. `@BeforeMethod` runs before each test method. Use the narrowest lifecycle scope needed.

### How do you control test order?
Use `priority` for a simple ordering requirement, groups and suite configuration for selection, or dependencies only when tests truly depend on each other. Independent tests are more reliable and parallelizable; avoid order-based shared state.

### Can priority be zero or negative?
Yes. The default priority is zero; lower values run before higher values. Do not rely on order among tests with equal priority—use explicit dependencies only when the dependency is real.

### Data-driven testing and `@DataProvider`?
Return rows of arguments from a `@DataProvider` and reference it from `@Test(dataProvider = "...")`. Keep datasets understandable and independent, use named external data for large matrices, and avoid putting secrets in source control.

```java
@DataProvider(name = "credentials")
public Object[][] credentials() {
    return new Object[][] { {"valid-user", "valid-secret"},
                            {"locked-user", "valid-secret"} };
}
```

### `@Parameters` versus `@DataProvider`?
`@Parameters` supplies values from suite XML, commonly environment-level configuration. A `@DataProvider` supplies multiple test-data rows and can generate them dynamically. Use configuration for browser/environment and a provider for input combinations.

### Hard and soft assertions?
A hard assertion stops the current test at the first failure. A soft assertion records multiple failures and requires `assertAll()` to fail the test; always call it or failures can be missed. Use hard assertions for prerequisites and soft assertions for independent checks in one result page.

### What is a TestNG listener?
A listener receives lifecycle events such as test start/success/failure and suite events. `ITestListener` is commonly used to attach screenshots/logs and report outcomes; `IRetryAnalyzer` can retry a failed test under a bounded, documented policy. Retries must not conceal flaky behavior or duplicate non-idempotent side effects.

### How do you rerun failed tests?
Use TestNG's generated failed-suite XML or a CI rerun mechanism to rerun only failures, preserving the original result. Track retry outcomes separately, investigate repeated flakes, and avoid changing a failed test to pass without understanding why.

### How do you run a method/class repeatedly?
TestNG supports invocation counts for repeated execution; a data provider can also create repetitions. Repetition is useful for detecting nondeterminism, but use isolated data and report each result; it is not a substitute for meaningful stress testing.

### Groups and test dependencies?
Groups label tests for selective suite runs (for example, smoke or regression). Dependencies enforce order and can skip dependent tests when a prerequisite fails; use them sparingly because tightly coupled tests reduce parallelism and failure diagnosis.

### How do you integrate Maven and TestNG?
Add the TestNG dependency and configure Maven Surefire (or the chosen runner) to discover and execute the intended suite, using Maven profiles/properties for environment configuration. Pin compatible versions and verify the same command locally and in CI.

### How do you run tests in parallel?
Configure suite/class/method parallelism and thread count only after making state thread-safe. Create a separate WebDriver and test data per test thread, use thread-safe reporting, and avoid static mutable state. Start with a small parallel subset and inspect failure patterns.
