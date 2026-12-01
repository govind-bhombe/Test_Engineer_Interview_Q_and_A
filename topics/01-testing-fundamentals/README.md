# Testing Fundamentals, Agile, and Defects

## Testing foundations

### What is the purpose of software testing?
Testing evaluates product risks and provides evidence about whether the software meets its requirements. It cannot prove the absence of defects; it helps the team find important failures early and make informed release decisions.

### Explain STLC and its relationship to SDLC.
The Software Testing Life Cycle commonly includes requirement analysis, test planning, test design, environment/data setup, execution, defect tracking, and closure. It overlaps the SDLC rather than occurring only at the end: QA reviews requirements early, tests continuously, and reports residual risks at release.

### What is a test scenario versus a test case?
A scenario is a high-level behavior or risk to verify; a test case is a reproducible set of preconditions, data, steps, and expected results. Example: “checkout handles payment failure” is a scenario; submitting a declined card and verifying no order is created is a test case.

### What makes a good test case?
It is traceable, focused, unambiguous, repeatable, and has observable expected results. Include a stable identifier, requirement, preconditions, data, steps, expected result, and priority; keep setup and cleanup explicit.

### What is a test plan, test strategy, and RTM?
A strategy describes the overall testing approach and principles; a plan applies that approach to a release, including scope, people, schedule, environments, entry/exit criteria, and risks. An RTM links requirements to test cases and results to expose coverage gaps and support impact analysis.

### Functional versus non-functional testing?
Functional testing checks what the system does, such as placing an order. Non-functional testing checks qualities such as performance, accessibility, usability, security, and resilience. Both should be prioritized against product and user risk.

### Smoke, sanity, regression, and retesting?
Smoke testing is a broad, shallow check that a build is testable. Sanity testing is a focused check of a changed area. Retesting verifies a specific fix; regression testing checks that changes did not break existing behavior.

### Black-box test design techniques?
Equivalence partitioning groups inputs expected to behave alike; boundary-value analysis targets edges; decision tables cover combinations of conditions; state-transition tests cover states and events; and pairwise testing reduces combinatorial combinations while covering pairs. Choose techniques based on the risk and business rules.

### What are negative tests and ad-hoc testing?
Negative tests check invalid, missing, unauthorized, or out-of-range inputs and verify safe, useful behavior. Ad-hoc testing is informal exploration without a detailed script; I still record the observed risk, data, and reproduction steps so useful findings can be repeated.

### Alpha versus beta testing?
Alpha testing is typically conducted internally in a controlled environment before broad release. Beta testing exposes a pre-release product to selected external users and environments to gather real-world feedback. Exact process varies by organization.

### Unit, integration, system, and acceptance testing?
Unit tests validate a small component, usually by developers. Integration tests check interactions between components or services; system tests validate end-to-end behavior; acceptance testing checks agreed business outcomes. A balanced suite favors fast lower-level checks and reserves UI end-to-end tests for critical journeys.

### Is 100% automation possible? Which tests should not be automated?
No. Some tests depend on human judgment, changing visual context, exploratory discovery, or one-time setup and may not justify automation. I automate stable, repeatable, high-value checks when maintenance cost is lower than the expected benefit.

### How do you choose what to automate?
Prioritize frequent regression paths, high-impact risks, repeatable workflows, and checks that provide fast feedback. Consider stability, test-data needs, execution cost, maintenance ownership, and whether API or component-level coverage is more reliable than UI coverage.

### How do you prioritize when time is limited?
Prioritize by customer impact, likelihood, change size, failure history, and dependency/financial/safety risk. Cover critical paths and high-risk boundaries first, communicate what is deferred and the residual risk, and agree the decision with product and engineering.

### What are entry and exit criteria?
Entry criteria define when testing can start—for example, a deployed build, agreed scope, and available environment/data. Exit criteria define the evidence needed to finish, such as critical tests passing, blocker defects resolved or accepted, and known risks communicated; they are agreed, not assumed to mean zero defects.

### When should testing stop?
When agreed exit criteria are met or the release decision-maker accepts the remaining risk. Time, coverage, defect trends, and unresolved critical issues inform the decision; testing can never establish that the product is defect-free.

## Defects

### Describe a defect life cycle.
A typical flow is New/Open → Triaged → Assigned → In Progress → Resolved → Retest → Closed, with Reopened if the issue persists. States vary by team; rejected, duplicate, deferred, and cannot-reproduce outcomes should include a reason.

### What should a useful bug report contain?
A concise title, build/environment, preconditions, reproducible steps, expected and actual results, frequency, impact, severity/priority rationale, and relevant evidence such as logs, screenshots, request IDs, or sanitized test data. Never attach credentials or sensitive customer data.

### Severity versus priority?
Severity describes technical or user impact; priority describes urgency/order of fixing. A cosmetic issue on a key launch page can be low severity but high priority, while a severe defect in an unused internal tool may be lower priority.

### Blocker versus critical defect?
A blocker prevents testing or a core workflow and has no reasonable workaround. A critical defect causes major data loss, security exposure, or failure of essential functionality. Use the team's definitions and document user and release impact.

### Deferred, rejected, duplicate, and reopened bugs?
Deferred means the team knowingly schedules the fix later; rejected means the report is not accepted as a defect (with rationale); duplicate points to an existing report; reopened means the fix failed or the issue recurred. Verify each outcome against evidence and requirements.

### How do you handle a developer who disagrees with a bug?
Reproduce it on the agreed build, share concise steps and evidence, and connect it to expected behavior or user impact. Ask what evidence would change the assessment and involve the product owner/triage process if interpretation remains disputed; keep the discussion factual.

## Agile and delivery

### Explain Agile and your role in a sprint.
Agile delivers in small increments with frequent feedback. In a sprint, an SDET can review stories and acceptance criteria, identify risks and testability gaps, prepare data/environments, automate suitable checks alongside development, execute exploratory and regression testing, triage defects, and report release confidence.

### What are the common Scrum ceremonies?
Sprint planning sets a goal and selects work; daily stand-up coordinates progress and blockers; refinement clarifies upcoming work; review demonstrates the increment and gathers feedback; retrospective identifies process improvements. Adapt the process to the team's needs rather than treating ceremonies as ends in themselves.

### What are velocity, burndown, and a spike?
Velocity is a team's historical completed-work measure, not an individual productivity score or cross-team comparison. A burndown chart shows remaining planned work over time. A spike is time-boxed investigation to reduce uncertainty, with findings or a decision as its output.

### What happens in the maintenance phase of the SDLC?
After release, teams monitor behavior, fix defects, adapt to platform/business changes, and improve performance or security. Testing continues through regression, compatibility, and data-migration checks; maintenance is not simply “support after development.”

### What are a user story and acceptance criteria?
A user story expresses a user need and intended value; acceptance criteria define observable conditions for considering it complete. I clarify ambiguous, negative, boundary, permission, and failure cases before automation begins.

### What do you contribute to a test estimate?
Break scope into test design, data, environment, automation, execution, triage, and reporting; account for dependencies, uncertainty, and regression impact. Use the team's estimation method (for example, story points or analogous tasks), state assumptions, and revisit the estimate as unknowns resolve.

### Test a search engine: high-level cases?
Verify relevant results for common and exact terms, no-results behavior, spelling/empty queries, filters/sort/pagination, special characters, permissions, and resilience to service errors. Check relevance with agreed examples rather than asserting unstable ranking for every query.

### Test a newly launched laptop: high-level scenarios?
Cover first boot/setup, core hardware and peripherals, OS/driver updates, battery/charging/thermal behavior, sleep/wake, network, recovery, and supported compatibility. Prioritize by user impact and model/configuration variation; run performance and endurance tests with measurable criteria.

### Test an online purchase flow?
Cover product availability and price, cart quantity/update/removal, address and delivery rules, payment success/decline/timeout, duplicate submission, confirmation and order persistence, and recovery after interruption. Validate totals and inventory across UI and service boundaries.

### Test a credit-card form or messaging app: negative cases?
For card entry, test missing/invalid number, expired date, invalid security code, unsupported address, and repeated submit; verify useful messages and no charge/order side effect. For messaging, test empty/oversized message, offline recipient, revoked permission, attachment limits, and retry/duplicate delivery behavior.

### What non-functional and device scenarios belong in a test plan?
For a video app, check playback startup, resolution changes, buffering/recovery, audio-video sync, captions, and network/device variation. For Bluetooth, check disabled radio, out-of-range device, pairing denial, reconnect, and unsupported device. Define measurable expectations with product teams.

### What are common types of performance testing?
Load testing checks expected demand; stress testing explores behavior beyond expected limits; spike testing checks sudden load changes; endurance/soak testing looks for degradation over time; scalability testing checks response to added load/resources; volume testing focuses on large data. Define workload, environment, and success thresholds before execution.

### What test-management and defect-management tools do?
Test-management tools organize cases, plans, execution, and traceability; defect tools track issues, ownership, state, and resolution. Some products combine these functions. Name only tools you have actually used.
