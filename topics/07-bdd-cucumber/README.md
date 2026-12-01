# BDD and Cucumber

## BDD fundamentals

### What is BDD, and how does it differ from TDD?
Behavior-Driven Development uses examples in shared domain language to clarify expected behavior among product, engineering, and QA. TDD is a development cycle of failing test, implementation, and refactoring, often at unit level; BDD can complement TDD but is not simply writing UI tests in Gherkin.

### What are Gherkin and feature files?
Gherkin is Cucumber's readable syntax for describing features and scenarios. A feature file typically contains `Feature`, optional `Rule`/`Background`, and one or more `Scenario` or `Scenario Outline` blocks with `Given`, `When`, `Then`, `And`, and `But`.

### What do Given, When, Then, And, and But mean?
`Given` establishes context, `When` describes an action/event, and `Then` states an observable outcome. `And` and `But` continue a step type for readability. The labels communicate intent; they do not enforce execution semantics by themselves.

### What are the benefits and trade-offs of BDD?
Well-written examples can expose ambiguity early and provide a shared acceptance record. Overly detailed UI-level Gherkin creates duplication and maintenance burden; keep scenarios focused on business behavior and put technical mechanics in reusable step/support code.

### Scenario versus Scenario Outline?
A `Scenario` describes one example. A `Scenario Outline` runs the same steps for each row in an `Examples` table. Use outlines for meaningful variations, not to hide unrelated test cases in one long matrix.

### Background versus hooks?
`Background` is visible feature-level setup that runs before each scenario in that feature (after any global hooks). Hooks such as `@Before`/`@After` perform technical lifecycle setup/cleanup, usually in Java. Put business context in `Background` when it helps readers; use hooks for infrastructure.

## Cucumber with Selenium and framework design

### How do you integrate Cucumber with Selenium in Java?
Add compatible Cucumber Java/runner and Selenium dependencies, write feature files, bind steps with Java definitions, and configure a runner/plugin for tags, glue, and reports. Create a fresh driver per scenario through a scoped context and close it in an after hook, including on failure.

### What are step definitions?
Step definitions bind Gherkin expressions to Java methods. Keep them thin: parse scenario inputs, call a page/service/domain helper, and assert outcomes. Avoid embedding all Selenium mechanics or business logic in step methods.

### How do you handle parameters?
Use Cucumber Expressions or regular expressions for typed values and data tables/doc strings for structured input. Validate table shape and convert to domain objects at the boundary; avoid overly broad patterns that match unrelated steps.

### What are hooks? How do you run code once per feature?
`@Before` and `@After` run around scenarios, optionally selected with tags. In supported Cucumber-JVM versions, `@BeforeAll` and `@AfterAll` are static hooks for the test run, not a feature-file-specific “first scenario” hook. Prefer scenario-scoped state; feature-wide shared mutable setup introduces order and parallelism problems.

### How do you pass data across step definitions?
Use a scenario-scoped context object injected through Cucumber's supported object factory/DI integration, or a scenario-scoped dependency. Do not use static fields: parallel scenarios can overwrite each other's state.

### What is the Runner and `CucumberOptions`?
The runner connects the test framework to Cucumber; options configure feature paths, glue packages, tags, plugins, and strictness according to the Cucumber-JVM version. Keep environment selection in explicit run configuration rather than hard-coding it in the runner.

### How do you use tags?
Tags classify scenarios, such as `@smoke` or `@api`, and runner filters select them. Keep tag conventions documented and avoid contradictory tag combinations that make CI scope unclear.

### How do you run multiple scenarios and run them in parallel?
The runner discovers scenarios under configured feature paths; tags can select a subset. Parallel execution depends on the chosen Cucumber/TestNG/JUnit integration and version. Make driver, scenario context, test data, and reporting scenario-scoped before enabling concurrency.

### How do you handle dependency injection?
Use the Cucumber object factory integration supported by the selected DI framework to provide scenario-scoped context/services. Avoid injecting a globally shared WebDriver into parallel scenarios; define lifecycle and scope explicitly.

### How do you implement POM in BDD?
Step definitions call page objects or domain tasks, which encapsulate locators and Selenium interaction. Keep feature wording focused on behavior and avoid exposing locator details in Gherkin.

### How do you generate reports?
Configure supported Cucumber plugins for machine-readable and human-readable reports, then publish them from CI with logs and screenshots linked to failed scenarios. Confirm plugin compatibility with the actual runner/Cucumber version.

### How do you integrate API tests with Cucumber?
Call an API client from the relevant step/support layer and validate contract/business outcomes. Keep API scenarios independent where possible; use API setup for UI tests only when setup itself is not what the UI test is intended to validate.

### What is `ScenarioContext`/`TestContext`?
It is a scenario-scoped holder for values needed across steps—such as a created entity ID or client response. Keep it typed and small, and reset it per scenario to prevent cross-test leakage.

### How do you debug a failing scenario?
Run the scenario alone with its tag/name, inspect step output and artifacts, verify glue matching and test data, then reproduce at the narrowest layer. Distinguish an undefined/mismatched step, assertion failure, infrastructure issue, and browser timing problem.

Common issues include missing glue configuration, undefined or ambiguous steps, incompatible runner/plugin versions, leaked scenario state, and hooks that depend on execution order. Use the runner's error output and a minimal scenario to isolate them; keep parallel scenarios independent.
