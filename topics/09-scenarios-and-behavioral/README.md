# Scenarios and Behavioral Interviews

Experience-based answers below are frameworks. Replace prompts with true examples from your own work; never invent project metrics or incidents.

## Personal introduction and project discussion

### Tell me about yourself. (60–90 seconds)
“I’m an SDET with about five years of experience in [product/domain]. I work across requirements, test design, automation, and release confidence. My strongest areas are [your real skills/tools], and in my current role I focus on [scope/ownership]. A recent example is [specific improvement and verifiable result]. I’m now looking for a role where I can contribute to [relevant team/product need].”

### Walk me through your current project and role.
Cover the product and users, team/release model, architecture at a high level, your ownership, test layers/tools, CI feedback, and one real challenge. Explain what you personally designed or changed and how the team measured the result; distinguish your contribution from the team's.

### What are your roles and responsibilities?
Describe work you actually do: requirement and risk reviews, test planning/design, API/UI automation, exploratory testing, data/environment coordination, CI triage, defect collaboration, and release reporting. Mention the balance that applies to your role rather than claiming ownership of every QA activity.

### How many tests do you automate in a sprint?
There is no meaningful fixed number: test complexity, setup, stability, and review effort vary. Explain how your team estimates automation work, chooses high-value cases, and tracks delivered coverage/maintenance against sprint capacity.

### Where do you write and manage test cases?
Name the system your team uses (test-management product, issue tracker, or code repository) and explain how cases link to requirements and execution evidence. Avoid treating spreadsheets as inherently wrong; evaluate traceability, collaboration, versioning, and reporting needs.

## Behavioral answer patterns

### Tell me about a time automation prevented a production issue.
Use STAR: describe the risk, how you added a check or surfaced a defect before release, who acted on the evidence, and the verified outcome. Do not claim a production escape was prevented unless you can explain the actual evidence and contribution.

### Describe a mistake you made and what you learned.
Choose a real, bounded example where you owned a test or communication mistake. Explain its impact, how you corrected it, and the process change that reduced recurrence; focus on learning rather than blaming others.

### How do you handle a tight deadline for critical testing?
Clarify release scope and risk, prioritize critical paths and changed/high-risk components, use the fastest appropriate test layers, and report untested areas and residual risk. Ask product/engineering to agree trade-offs rather than silently reducing coverage.

### What if a developer says a bug is not reproducible?
Provide build/environment, clean steps, data, frequency, logs/screenshots/request IDs, and expected behavior. Pair to reproduce and clarify the contract; if still disputed, use the team's triage process and keep the discussion objective.

### How would you approach an unfamiliar tool or application?
Read its architecture/docs and user flows, identify a small representative workflow, build a focused proof of concept, and validate CI/platform constraints. Compare it to existing tools on team fit, reliability, support, and cost before recommending adoption.

### Have you convinced a team to adopt a tool or process?
Use a real example: state the pain, propose a small experiment with success criteria, gather feedback, compare trade-offs, and explain the adoption or decision not to adopt. Do not portray a tool choice as successful without evidence.

### How do you handle ownership, adaptability, and communication?
Give one specific example: make the risk or blocker visible early, agree an owner and next step, adjust when evidence changes, and close the loop with stakeholders. Escalate with options and impact, not only a problem statement.

### What are your long-term career plans?
Connect your next steps to deeper quality engineering ownership—such as improving test architecture, mentoring, risk strategy, and CI feedback—while remaining interested in the team's actual roadmap. Keep the answer credible and aligned with your own goals.

## Practical scenarios

### A feature is not fully developed. What do you do?
Review the draft story/design and identify open acceptance criteria, dependencies, and risks. Agree stable API/UI contracts and test hooks early; test completed slices and exploratory behaviors, and mark blocked cases explicitly instead of automating unstable assumptions.

### A test fails. What is your next step?
Determine whether the failure is product, test, data, environment, or infrastructure. Reproduce with the recorded build and inputs, inspect artifacts and logs, then raise a defect or fix the test with evidence. Preserve the original failure and communicate impact.

### The application changes and automation breaks. How do you respond?
Check whether the change is intended and whether the expected behavior or contract changed. Update affected page/service abstractions and assertions, remove obsolete tests, and add coverage for the new behavior; do not make a broad locator substitution without verifying the user flow.

### A test takes a long time. Should it be manual or automated?
Decide from repeat frequency, risk, stability, execution cost, data setup, and maintenance—not duration alone. A slow one-off check may stay manual; a repeatedly run long workflow may justify automation at API/component level or targeted optimization.

### A test passed yesterday but fails today. How do you troubleshoot?
Compare code/build, environment, dependencies, data, browser versions, and service health; inspect recent changes and artifacts. Re-run narrowly to establish reproducibility, then isolate the changing dependency or race instead of immediately adding a sleep or retry.

### Design tests for a booking flow (venue, date, payment, confirmation).
Cover search/availability, venue/date boundaries and time zones, price/tax/fees, inventory contention, valid/declined/timeout payments, duplicate submission, cancellation/refund, and confirmation/persistence. Verify no reservation or charge is duplicated after retries and test critical rules through the appropriate API and UI layers.

### How would you test a food-delivery app using geolocation?
Test permission granted/denied/revoked, GPS unavailable/stale/low accuracy, boundary coordinates around service zones, address-to-coordinate mismatch, location updates while ordering, and map/service failures. Use controlled location fixtures or provider test hooks; verify delivery eligibility, fees, ETA, and privacy behavior without depending on live GPS.

### How do you test a banking application?
Prioritize balances/ledger correctness, authorization and role boundaries, transfers and idempotency, limits, fees, auditability, session handling, and failure recovery. Use synthetic data and approved environments; coordinate security/performance testing with specialists and avoid exposing real customer information.

### What is security testing for banking apps?
At a high level, verify authentication, authorization, secure session behavior, sensitive-data protection, audit trails, input handling, and safe error responses against approved requirements. Follow the organization's security process and approved tools; do not test production systems without authorization.

### How do you test an existing/legacy application?
Map critical workflows, dependencies, known defects, and data constraints; establish a smoke baseline and characterize current behavior. Add tests around high-risk changes first, then improve testability incrementally without mistaking undocumented behavior for desired behavior.

### A team member changes a shared utility and tests fail. What do you do?
Compare the contract before/after, identify affected callers, and reproduce one representative test. Agree whether the change or caller is wrong, add a focused regression test, and run impacted then broader suites with artifacts.

### How do you decide mock data versus real data?
Use mocks/stubs for deterministic isolation and failure-path control; use real services/data in integration/contract tests when interaction behavior is the risk. Avoid using mocks as the only evidence for a service contract. Use disposable synthetic records and cleanup for shared environments.

## Interview-specific technical prompts

### Write XPath for a label named “Senior Citizen”.
If the text is inside the label element, a starting point is `//label[normalize-space(.)='Senior Citizen']`. If the visible text is in a nested element or the label is associated with an input, inspect the DOM and scope the locator by the actual relationship; do not assume one XPath fits every page.

### A flow starts in nested frames, and clicking opens a login in a new tab. How do you automate it?
Wait for and switch into each frame in sequence, locate and click the target, wait for the window-handle count to increase, then switch to the new handle and verify the login page. Use explicit waits and return to the original window/frame context only when the scenario requires it.

```java
String original = driver.getWindowHandle();
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("frameA"));
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("frameB"));
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("frameC"));
driver.findElement(targetLocator).click();
wait.until(d -> d.getWindowHandles().size() > 1);
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(original)) {
        driver.switchTo().window(handle);
        break;
    }
}
wait.until(ExpectedConditions.visibilityOfElementLocated(loginLocator));
```

### How do you pass the browser from Jenkins to a Cucumber step?
Pass a non-secret parameter (for example `-Dbrowser=firefox`) from the Jenkins pipeline into the test command. Read and validate it in a configuration/driver factory, create the driver before the scenario, and expose that scenario-scoped driver through the context injected into step definitions. Do not parse Jenkins environment variables inside every step.

### How do you ensure code runs before only the first scenario in a feature?
Cucumber hooks are generally run-scoped or scenario-scoped, not a feature's first-scenario lifecycle. If truly feature-specific one-time setup is required, prefer explicit external fixture/setup or redesign scenarios to be independent; relying on execution order breaks parallel execution. In supported versions `@BeforeAll` runs once for the test run, not once per feature.

### How do you resolve a missing Cucumber step implementation?
Run the scenario and inspect the undefined-step output/snippet, verify the glue package is configured, then add a matching step definition or correct the expression. Check for duplicate/ambiguous matches and keep the new method thin.

### Static or dynamic test data?
Use static fixtures for stable reference cases; generate unique dynamic data for workflows that create or mutate entities and for parallel runs. Make generation deterministic when reproducibility matters, record identifiers for diagnosis, and define cleanup.

### How do you resolve Git conflicts?
Fetch/pull the agreed base, identify overlapping changes, inspect both sides and surrounding behavior, then resolve semantically rather than accepting one side wholesale. Run formatter/tests and review the resulting diff before committing; communicate if the conflict reflects a design disagreement.
