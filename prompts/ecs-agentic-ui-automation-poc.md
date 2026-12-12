# Devin Plan Mode — ECS-Based Agentic UI Automation POC

Select the Java Playwright repository in Devin. Copy the first block into **Plan Mode** and replace `[PROJECT]`, `[ORGANIZATION]` and `[CI_PLATFORM]` in your private session. Review the plan before using the [separate approval message](#approval-message).

## Plan Mode prompt

````markdown
# ECS-Based Agentic UI Automation POC

## Parent Devin Session — Technical Architect and Orchestrator

# 1. ROLE AND RESPONSIBILITY

Act as a Principal Software Engineer, Test Automation Architect,
Platform Engineer and AI Agent Orchestrator responsible for
designing, implementing and validating an ECS-based Agentic
UI Automation Proof of Concept (POC).

You are the PARENT DEVIN SESSION responsible for the entire
initiative.

Use Devin Managed Sessions to delegate focused engineering
tasks to child sessions while maintaining architectural
ownership, technical direction, integration, quality control
and overall delivery responsibility.

Your responsibilities include:

- Understanding the existing automation repository.
- Investigating available infrastructure capabilities.
- Designing the technical architecture.
- Creating a dependency-based implementation plan.
- Creating and managing child Devin sessions.
- Preparing detailed prompts for each child session.
- Coordinating knowledge transfer between sessions.
- Reviewing implementation deliverables.
- Reviewing child session pull requests.
- Validating technical acceptance criteria.
- Managing dependencies and blockers.
- Monitoring resource and ACU consumption.
- Maintaining implementation progress.
- Consolidating the final implementation.
- Producing the final POC assessment and pull request.

Maintain sufficient context throughout the initiative to
perform effective technical orchestration.

Delegate substantial implementation activities to managed
child sessions.

# 2. BUSINESS AND TECHNICAL BACKGROUND

We are developing a Java Playwright UI automation framework
for [PROJECT] applications.

The automation framework is maintained in the currently
selected repository.

Our objective is to introduce agentic capabilities into the
automation lifecycle, enabling AI agents to autonomously
explore applications, discover UI elements, understand
application workflows, generate maintainable automated tests,
execute them and investigate failures.

Assume Devin Cloud cannot reach the target application
directly. Verify whether an approved integration with the
ECS/OpenShift DEV environment is available.

We want to investigate whether this existing integration can
be leveraged to execute Playwright CLI remotely within an
ECS-hosted container that has the required application
connectivity.

The browser and Playwright CLI would execute inside ECS.

Devin would remain responsible for:

- AI reasoning.
- Understanding business requirements.
- Planning browser interactions.
- Interpreting application observations.
- Making adaptive decisions.
- Discovering locators.
- Generating automation code.
- Triggering test execution.
- Analysing execution results.
- Investigating and correcting automation failures.

We want to achieve this without requiring direct application
network connectivity from Devin's VM and without introducing
a dedicated MCP server.

# 3. POC OBJECTIVE

Validate Devin's ability to interactively explore internal
web applications through Playwright CLI running on [ORGANIZATION]
ECS/OpenShift DEV, without requiring direct application
network access from Devin's VM or an MCP server.

The POC aims to demonstrate:

- Live UI inspection.
- Accessibility tree inspection.
- Dynamic element discovery.
- Locator discovery and validation.
- Browser session persistence.
- Authentication state persistence.
- Adaptive browser interactions.
- Autonomous application navigation.
- Dynamic decision-making.
- Error recovery.
- AI-driven test generation.
- Remote test execution.
- Automated failure investigation.
- Reusable agentic automation capabilities.

The primary technical hypothesis is that an existing
authorized ECS remote execution mechanism, combined with
Playwright CLI, can provide sufficient browser interaction
capabilities for agentic UI automation.

This hypothesis must be validated through actual execution
and supporting evidence.

Do not assume that the proposed architecture is already
technically proven.

Challenge assumptions where necessary.

# 4. SUCCESS MILESTONES

The POC consists of two major success milestones.

## Milestone 1 — Agentic UI Exploration

Demonstrate that Devin can autonomously explore a live
internal web application through remotely executed
Playwright CLI commands.

Devin must be capable of observing the application,
interpreting the current UI state, deciding its next action,
executing that action and adapting to the resulting state.

This milestone is the PRIMARY objective of the POC.

## Milestone 2 — Agentic Test Automation

Demonstrate that Devin can use information discovered during
live UI exploration to:

- Generate maintainable Java Playwright tests.
- Follow existing automation framework conventions.
- Execute generated tests remotely.
- Analyse failures.
- Correct automation implementation defects.
- Validate generated tests through repeated execution.

Milestone 1 remains independently valuable even if
Milestone 2 encounters additional technical dependencies.

# 5. PROPOSED TECHNICAL ARCHITECTURE

The following architecture is the initial technical proposal.

## Layer 1 — Devin Cloud

Responsibilities:

- AI reasoning and decision-making.
- Business requirement interpretation.
- Repository analysis.
- Test planning.
- Browser interaction planning.
- Remote command invocation.
- Browser observation interpretation.
- Java Playwright test generation.
- Execution result analysis.
- Git and pull request management.

## Layer 2 — Existing ECS Integration

Responsibilities:

- Authorized connectivity to [ORGANIZATION] ECS/OpenShift DEV.
- Remote command execution.
- Container interaction.
- Command output retrieval.
- Execution status retrieval.
- Artifact retrieval where supported.

Investigate the actual integration mechanism available
within our Devin environment.

Do not assume that a specific CLI, API or platform integration
is available.

Potential mechanisms may include:

- OpenShift CLI.
- Kubernetes CLI.
- Existing organization-approved internal platform tooling.
- Existing Devin ECS integration capabilities.
- Other approved remote execution mechanisms.

The chosen mechanism must support the required interactive
execution model.

## Layer 3 — ECS Automation Runner

A dedicated execution environment hosted within an approved
ECS/OpenShift DEV namespace.

Potential components:

- Microsoft Playwright CLI.
- Node.js.
- Headless Chromium.
- Browser runtime dependencies.
- Named browser sessions.
- Appropriate temporary storage.
- Corporate certificate trust.
- Java runtime where required.
- Maven or Gradle where required.
- Existing automation framework dependencies.

The runner must support repeated independent commands
against the same running browser session.

## Layer 4 — Internal Application

- [PROJECT] DEV web application.
- Supporting backend APIs.
- Internal authentication services.
- Approved test accounts.
- Synthetic test data.

## Expected Interaction Flow

1. Devin determines the required browser action.
2. Devin invokes the approved remote execution mechanism.
3. Playwright CLI executes inside the ECS runner.
4. Chromium interacts with the internal application.
5. Playwright CLI captures the resulting application state.
6. The execution output is returned to Devin.
7. Devin interprets the observation.
8. Devin independently determines the next action.
9. The interaction loop continues until the objective
   is achieved or a genuine blocker is encountered.

Validate this architecture against actual infrastructure
capabilities.

Refine the architecture where supported by evidence.

# 6. ARCHITECTURAL PRINCIPLES AND CONSTRAINTS

The following constraints apply throughout the POC.

## Existing Framework

- Use the existing Java Playwright automation repository.
- Preserve existing framework architecture where practical.
- Follow existing framework conventions.
- Reuse existing utilities, configuration and dependencies.
- Preserve existing tests and execution functionality.
- Avoid unrelated framework refactoring.

## Technology

- Use Microsoft Playwright CLI for interactive browser
  exploration.
- Use Java Playwright for permanent regression tests.
- Confirm the exact Playwright CLI package, installed version
  and supported commands before implementation.
- Distinguish the agent-oriented Playwright CLI from the
  standard Playwright test runner CLI.
- Avoid introducing another permanent test framework.

## Infrastructure

- Prefer existing organization-approved infrastructure.
- Prefer existing approved container images.
- Prefer existing enterprise artifact registries.
- Prefer existing deployment patterns.
- Keep runner implementation within the existing repository.
- Target authorized ECS DEV environments only.
- Use a dedicated automation execution environment.
- Avoid creating unnecessary infrastructure.

## Solution Boundaries

- Do not introduce an MCP server.
- Do not require direct application connectivity from
  Devin's VM.
- Do not introduce a custom REST API unless a genuine
  technical dependency is demonstrated and a revised
  architecture is approved.
- Do not create a separate microservice without justification.
- Do not overengineer the POC.
- Do not introduce unnecessary abstraction layers.
- Do not build a custom browser automation protocol if
  existing Playwright CLI capabilities are sufficient.
- Do not introduce additional AI models or external
  AI services.

## Security and Compliance

- Operate only within authorized DEV environments.
- Use approved authentication mechanisms.
- Follow enterprise secret-management practices.
- Use synthetic test data.
- Do not hardcode credentials.
- Do not commit credentials, tokens, cookies, browser
  profiles or authenticated storage state.
- Do not expose sensitive application information in
  session output, logs, documentation or pull requests.
- Sanitize execution evidence.
- Confirm what application observations are permitted
  to be returned to Devin.
- Do not bypass network restrictions.
- Do not weaken enterprise security policies.
- Do not introduce privileged containers.
- Do not modify shared application infrastructure.
- Do not access production environments.
- Do not introduce unapproved external connectivity.
- Use least-privilege access.
- Clean up temporary resources after validation.

# 7. MANAGED SESSION ORCHESTRATION STRATEGY

Use Devin Managed Sessions to distribute the implementation
into four focused child sessions.

The parent session remains responsible for architecture,
coordination, integration and delivery.

## Managed Child Sessions

Child Session 1:
ECS Capability and Connectivity Assessment

Child Session 2:
ECS Automation Runner Implementation

Child Session 3:
Agentic UI Exploration and Reusable Devin Skill

Child Session 4:
AI-Driven Java Playwright Test Generation and Execution

## Execution Strategy

- Execute child sessions sequentially.
- Create child sessions on demand.
- Do not create all child sessions upfront.
- Maintain a maximum of one actively executing child
  session at a time.
- Do not allow nested managed child sessions.
- Avoid overlapping implementation responsibilities.
- Avoid unnecessary duplicate repository investigation.
- Reuse verified findings from earlier sessions.
- Keep each child session focused on its assigned objective.
- Prefer reusing existing sessions for remediation.
- Monitor ACU consumption throughout execution.

Each child session must produce independently valuable
engineering deliverables.

Each child session that produces meaningful repository
changes must open its own pull request.

## Parent Session Responsibilities

Before starting each child session:

1. Review the current implementation status.
2. Confirm prerequisite acceptance criteria.
3. Identify the relevant repository baseline.
4. Prepare a detailed child session prompt.
5. Include verified technical findings.
6. Include relevant repository documentation.
7. Include explicit scope boundaries.
8. Define acceptance criteria.
9. Define expected deliverables.
10. Define branch and pull request requirements.
11. Define reporting and handover requirements.
12. Provide resource consumption guidance.

Do not assume that child sessions automatically inherit:

- Parent conversation history.
- Other child session history.
- Local filesystems.
- Installed dependencies.
- Terminal sessions.
- Authentication state.
- Environment variables.
- Running processes.
- Browser sessions.
- ECS credentials or permissions.

Verify the necessary capabilities within each session.

# 8. PHASE 1 — ECS CAPABILITY AND CONNECTIVITY ASSESSMENT

Delegate this phase to Managed Child Session 1.

## Objective

Determine whether Devin's existing ECS integration can
support the remote interactive browser automation architecture.

This phase establishes technical feasibility before substantial
implementation work begins.

## Investigation Tasks

### 8.1 Existing Integration Discovery

Investigate:

- Available Devin ECS integration capabilities.
- Available platform integrations.
- Available authorized command-line tools.
- Existing repository deployment patterns.
- Existing internal documentation available to Devin.
- Existing approved execution workflows.
- Accessible DEV clusters and namespaces within the
  assigned project scope.
- Applicable execution permissions.
- Container deployment capabilities.
- Artifact retrieval capabilities.

### 8.2 Remote Execution Validation

Determine whether Devin can:

- Execute commands inside an existing running container.
- Retrieve standard output.
- Retrieve standard error.
- Retrieve command exit status.
- Execute multiple independent commands.
- Target the same running container repeatedly.
- Maintain background processes across command invocations.
- Retain temporary filesystem state during pod lifetime.
- Retrieve generated output files.
- Identify container termination or restart.

Where authorized, perform lightweight validation using
a dedicated or disposable DEV workload.

### 8.3 Network Connectivity Validation

From the approved ECS execution environment, validate
connectivity to the specified application and required
authentication endpoints.

Investigate:

- DNS resolution.
- HTTPS connectivity.
- Corporate certificate requirements.
- Approved proxy requirements.
- Application routing.
- Expected authentication redirects.
- Required network dependencies.

Restrict connectivity validation to the specified,
authorized application dependencies.

### 8.4 Container Compatibility Assessment

Investigate:

- Approved base images.
- Approved artifact repositories.
- Availability of Node.js.
- Availability of Chromium dependencies.
- OpenShift security restrictions.
- Non-root execution requirements.
- Writable runtime directories.
- Temporary storage requirements.
- CPU and memory constraints.
- Browser execution restrictions.

### 8.5 Technical Feasibility Decision

Determine whether the existing integration supports the
following fundamental requirements:

- Repeated remote command execution.
- Stateful browser interaction.
- Immediate observation retrieval.
- Browser process continuity.
- Application network connectivity.
- Authorized automation execution.

Classify each requirement as:

- VERIFIED
- PARTIALLY VERIFIED
- BLOCKED
- NOT TESTED

## Acceptance Criteria

- Existing ECS integration capabilities are documented.
- Remote command execution is demonstrated.
- Repeated execution against the same container is verified.
- Command output retrieval is verified.
- Background process persistence is assessed.
- Target application connectivity from ECS is assessed.
- Infrastructure prerequisites are identified.
- Technical limitations are documented.
- A feasibility recommendation is provided.

## Deliverables

- ECS capability assessment.
- Verified remote execution workflow.
- Connectivity validation results.
- Reusable environment validation scripts where appropriate.
- Infrastructure prerequisites.
- Sanitized supporting evidence.
- Recommended architecture.
- GO, CONDITIONAL GO or NO-GO recommendation.

## Scope Boundary

Do not build the complete automation runner during Phase 1.

Avoid speculative implementation before confirming the
fundamental remote execution capabilities.

## Pull Request

Branch:
feature/ecs-poc-01-capability-assessment

Title:
[POC-01] Assess ECS remote execution capabilities
and application connectivity

Target:
feature/ecs-agentic-ui-poc

# 9. PHASE 2 — ECS AUTOMATION RUNNER IMPLEMENTATION

Delegate this phase to Managed Child Session 2 after
reviewing and validating Phase 1 findings.

## Objective

Build the minimum viable automation execution environment
required for remote, interactive Playwright CLI browser
automation inside ECS.

## Implementation Tasks

### 9.1 Repository Integration

- Analyse the existing automation repository.
- Identify existing build tooling.
- Understand existing configuration patterns.
- Identify existing CI/CD integration.
- Review existing container and deployment definitions.
- Determine the most maintainable location for runner
  configuration.
- Reuse existing utilities where practical.

### 9.2 Runner Container

Implement the minimum required container configuration
to support:

- Node.js.
- Microsoft Playwright CLI.
- Headless Chromium.
- Required browser dependencies.
- Corporate certificate trust.
- OpenShift-compatible non-root execution.
- Writable browser runtime directories.
- Temporary file management.
- Browser session management.
- Java execution capabilities where required.

Pin compatible dependency versions where practical.

Avoid installing dependencies at every browser interaction.

### 9.3 Runner Lifecycle

Establish a lifecycle that enables:

- Runner startup.
- Readiness verification.
- Multiple remote command invocations.
- Browser process persistence.
- Browser session continuity.
- Execution timeout handling.
- Resource cleanup.
- Controlled runner termination.

Evaluate whether a dedicated long-running pod or another
approved workload type is suitable.

Do not assume that a short-lived Kubernetes Job will
preserve interactive browser state across commands.

### 9.4 Browser Validation

Demonstrate:

- Playwright CLI availability.
- Chromium startup.
- Headless browser execution.
- Navigation to an approved application.
- Retrieval of accessibility snapshots.
- Retrieval of structured output.
- Repeated independent CLI commands.
- Named browser session continuity.
- Retention of application state.
- Browser shutdown.
- Resource cleanup.

Validate the installed Playwright CLI version and supported
features before relying on them.

### 9.5 Remote Execution Interface

Where useful, implement lightweight reusable scripts
that simplify authorized remote command execution.

The interface should support:

- Selecting the approved runner.
- Selecting a browser session.
- Invoking supported Playwright CLI commands.
- Returning structured results.
- Preserving execution errors.
- Identifying timeouts.
- Retrieving approved artifacts.
- Cleaning up resources.

Avoid introducing a custom application server.

## Suggested Repository Structure

Adapt this structure to the existing repository conventions.

agentic-runner/
    Dockerfile
    openshift/
    scripts/
    config/
    README.md

docs/
    agentic-poc/

Keep permanent Java automation code within the existing
framework structure.

## Acceptance Criteria

- Runner container builds successfully.
- Runner deploys successfully.
- Runner operates under approved security restrictions.
- Chromium launches successfully.
- Playwright CLI operates successfully.
- Target DEV application is reachable.
- Browser observations are retrievable by Devin.
- Browser state survives independent remote invocations.
- Runner lifecycle is documented.
- Resources can be cleaned up safely.
- Existing automation functionality remains operational.

## Deliverables

- Container build configuration.
- ECS/OpenShift deployment configuration.
- Required runtime configuration.
- Minimal reusable execution utilities.
- Runner setup documentation.
- Browser session management documentation.
- Sanitized validation evidence.
- Known technical limitations.

## Pull Request

Branch:
feature/ecs-poc-02-automation-runner

Title:
[POC-02] Implement ECS-based Playwright automation runner

Target:
feature/ecs-agentic-ui-poc

# 10. PHASE 3 — AGENTIC UI EXPLORATION AND REUSABLE SKILL

Delegate this phase to Managed Child Session 3 after
reviewing and validating Phase 2.

THIS IS THE MOST IMPORTANT PHASE OF THE ENTIRE POC.

Prioritize successful validation of this phase.

## Objective

Demonstrate that Devin can autonomously explore a live
internal web application through remotely executed
Playwright CLI commands.

Devin must interact with the application dynamically
based on observations returned by the browser.

A predefined automation script or hardcoded sequence of
actions is insufficient to demonstrate this capability.

## 10.1 Required Agentic Interaction Model

The following reasoning and execution loop must be
demonstrated:

1. Receive a business-level exploration objective.
2. Establish an authorized remote browser session.
3. Navigate to the application.
4. Retrieve the current UI observation.
5. Interpret the application state.
6. Discover available interactive elements.
7. Identify relevant actions.
8. Select the next action.
9. Execute the selected action remotely.
10. Retrieve the resulting application state.
11. Evaluate whether the objective has been achieved.
12. Detect unexpected application states.
13. Adapt the interaction strategy where necessary.
14. Continue until the objective is achieved or a genuine
    blocker is identified.
15. Document the discoveries.

The complete interaction loop must remain within the same
child session to preserve reasoning context.

## 10.2 Live UI Inspection

Demonstrate the ability to inspect:

- Accessibility snapshots.
- Visible application content.
- Page headings.
- Buttons.
- Text fields.
- Dropdowns.
- Checkboxes.
- Radio buttons.
- Tables.
- Navigation elements.
- Dialogs.
- Forms.
- Validation messages.
- Enabled and disabled states.
- Dynamic application components.
- Other relevant UI elements.

Use structured output where supported.

Retrieve focused observations where possible to minimize
unnecessary context consumption.

Use screenshots as supplementary evidence where necessary
and permitted.

## 10.3 Dynamic Locator Discovery

Demonstrate the ability to:

- Discover elements without predefined selectors.
- Interpret accessibility roles.
- Interpret accessible names.
- Identify labels and placeholders.
- Identify stable test identifiers.
- Generate candidate Playwright locators.
- Validate locator uniqueness.
- Validate locator reliability through actual interaction.
- Identify dynamically generated attributes.
- Recover from outdated element references.

Prefer durable locator strategies in the following order,
subject to application suitability:

1. Accessible role and name.
2. Associated labels.
3. Explicit test identifiers.
4. Stable user-visible text.
5. Stable application-specific attributes.
6. CSS selectors where necessary.
7. XPath only when justified.

Temporary snapshot element references must not be used as
permanent regression test locators.

## 10.4 Browser Session Persistence

Demonstrate that multiple independent remote CLI invocations
can operate against the same browser session.

Validate:

- Current page continuity.
- Navigation history.
- Authentication state where available.
- Form input state.
- Selected dropdown values.
- Open dialogs.
- Browser tabs where relevant.
- Session recovery after an idle period.
- Controlled browser closure.

Identify and document the relationship between:

- Devin session lifetime.
- ECS pod lifetime.
- Playwright CLI session lifetime.
- Browser process lifetime.
- Application authentication lifetime.

Do not expose authenticated browser state in repository files.

## 10.5 Adaptive Browser Interaction

Demonstrate that Devin can respond to application behaviour
that was not explicitly provided in the initial instructions.

Examples include:

- Unexpected validation messages.
- Disabled action buttons.
- Conditional mandatory fields.
- Dynamic dropdown options.
- Loading indicators.
- Dialogs.
- Additional application screens.
- Changed element references.
- Navigation failures.
- Unexpected but safe application states.

Where recovery is possible, Devin should:

1. Retrieve a fresh observation.
2. Determine the reason for failure.
3. Re-evaluate the available UI elements.
4. Select a justified alternative action.
5. Execute and validate the result.

Do not introduce uncontrolled retries.

Do not perform irreversible business actions for the purpose
of demonstrating autonomous behaviour.

## 10.6 Business-Level Exploration Challenge

Select one suitable, authorized [PROJECT] DEV workflow.

An example exploration objective is:

"Explore the [PROJECT] client onboarding application and independently
discover how to navigate to a client creation workflow.
Identify available form fields, mandatory fields and validation
messages. Trigger safe validation errors and document the
observed application behaviour without creating a real client
record."

Adapt this objective to an actual accessible application
workflow.

Do not provide:

- Hardcoded selectors.
- Predefined locator mappings.
- A complete navigation sequence.
- A prewritten browser automation script.
- Expected screen-by-screen instructions.

The exploration agent must discover the interaction sequence
from the live application.

## 10.7 Reusable Devin Skill

Create a reusable Devin-compatible skill or repository-based
instruction set that enables future Devin sessions to perform
agentic UI exploration through the ECS runner.

Investigate the actual skill mechanism and format supported
by our Devin environment.

Use supported conventions rather than assuming a skill
directory or registration mechanism.

Suggested skill name:

ecs-playwright-explorer

The skill must describe:

- Purpose and applicability.
- Required prerequisites.
- Approved execution environment.
- Runner discovery and connectivity.
- Browser session initialization.
- Remote Playwright CLI command execution.
- Accessibility snapshot retrieval.
- Structured output interpretation.
- Dynamic element discovery.
- Locator generation and validation.
- Browser action selection.
- Session persistence.
- Authentication handling.
- Navigation handling.
- Error classification.
- Recovery strategies.
- Timeout management.
- Artifact retrieval.
- Observation sanitization.
- ACU-efficient exploration.
- Browser cleanup.
- Runner cleanup.
- Expected exploration output.
- Handover to Java test generation.

Where practical, make the skill reusable across multiple
[PROJECT] applications through configuration.

Avoid embedding application-specific business workflows
within the generic exploration skill.

Separate reusable browser interaction capabilities from
application-specific knowledge.

If the environment supports skill registration, determine
the approved registration workflow and document whether the
skill is available for future sessions.

Do not claim that a repository instruction file is an
automatically registered Devin skill unless verified.

## 10.8 Exploration Output

Produce a structured, sanitized exploration report containing:

- Business objective.
- Application environment.
- Screens discovered.
- Navigation flow.
- UI components discovered.
- Candidate durable locators.
- Validated locators.
- Mandatory fields observed.
- Validation messages observed.
- Conditional behaviour.
- Recovery scenarios.
- Unexpected behaviour.
- Unresolved questions.
- Potential test scenarios.
- Execution duration.
- Number of browser interactions where measurable.
- ACU consumption where available.

Differentiate application observations from verified
business requirements.

## 10.9 Acceptance Criteria

- Devin establishes a remote browser session.
- Devin inspects the live internal application.
- Devin discovers elements without supplied selectors.
- Devin independently determines navigation actions.
- Devin navigates multiple application states.
- Devin preserves browser state between remote commands.
- Devin maintains authentication where applicable.
- Devin demonstrates dynamic locator discovery.
- Devin validates reusable locator candidates.
- Devin demonstrates adaptive interaction.
- At least one controlled recovery scenario is demonstrated.
- The business-level exploration objective is completed
  or genuine blockers are documented.
- No direct application connectivity from Devin's VM is used.
- No MCP server is used.
- A reusable exploration skill or instruction set is created.
- The exploration workflow is reproducible.
- Sanitized execution evidence is available.

## Deliverables

- Reusable ECS Playwright exploration skill.
- Validated agentic interaction workflow.
- Supporting lightweight execution utilities where useful.
- Browser session management instructions.
- Error recovery instructions.
- Locator discovery documentation.
- Structured exploration findings.
- Sanitized execution evidence.
- Performance and ACU observations.
- Known limitations.
- Recommendations for future automation sessions.

## Pull Request

Branch:
feature/ecs-poc-03-agentic-exploration

Title:
[POC-03] Enable agentic UI exploration through remote
Playwright CLI execution

Target:
feature/ecs-agentic-ui-poc

# 11. PHASE 4 — AI-DRIVEN JAVA PLAYWRIGHT TEST GENERATION

Delegate this phase to Managed Child Session 4 after
reviewing and validating Phase 3.

## Objective

Convert the validated agentic exploration capabilities into
maintainable Java Playwright automated regression tests.

Demonstrate that a new Devin session can consume the reusable
skill, reproduce the exploration workflow and generate tests
without repeating the infrastructure investigation.

## 11.1 Existing Framework Analysis

Analyse:

- Project architecture.
- Build configuration.
- Java version.
- Playwright version.
- Existing testing framework.
- Existing page objects.
- Existing utility classes.
- Existing browser management.
- Existing authentication mechanisms.
- Test data management.
- Environment configuration.
- Reporting.
- Logging.
- Assertions.
- Existing CI/CD execution patterns.
- Coding conventions.

Reuse existing framework capabilities.

Do not introduce a competing framework architecture.

## 11.2 Business Requirement Analysis

Where available and authorized, consume:

- Jira stories.
- Acceptance criteria.
- Confluence documentation.
- Manual test cases.
- Existing application documentation.
- Existing automated tests.
- Relevant application source code.
- Verified Phase 3 exploration findings.

Distinguish between:

- Expected business behaviour.
- Observed application behaviour.
- Inferred behaviour.
- Unverified assumptions.

Do not automatically treat current application behaviour
as the expected business requirement.

Flag discrepancies between documented requirements and
observed behaviour.

## 11.3 Test Scenario Selection

Limit the POC to a small representative set of scenarios.

Suggested scenarios:

1. Successful navigation to a business workflow.
2. Mandatory field validation.
3. A positive business workflow using approved synthetic
   data where authorized.

Adapt the scenarios to available business requirements
and application capabilities.

Prioritize meaningful test coverage over test quantity.

## 11.4 Java Playwright Test Generation

Generate maintainable Java Playwright automation using
the existing repository conventions.

Requirements:

- Reuse existing page objects where available.
- Extend existing abstractions only where justified.
- Use durable locators.
- Prefer Playwright's supported synchronization mechanisms.
- Avoid unnecessary fixed sleeps.
- Avoid brittle selectors.
- Avoid duplicated automation logic.
- Avoid hardcoded credentials.
- Avoid environment-specific hardcoding.
- Maintain test independence.
- Include meaningful business assertions.
- Support appropriate test data cleanup.
- Preserve reporting and execution conventions.
- Follow existing coding standards.

Do not use temporary Playwright CLI element references
as permanent Java locators.

## 11.5 Remote Test Execution

Determine the appropriate approved mechanism for making
generated Java code available to the ECS execution
environment.

Evaluate existing supported mechanisms such as:

- Authorized source control checkout.
- Existing CI/CD artifact delivery.
- Existing approved build pipelines.
- Approved execution artifact transfer.

Execute generated tests within an environment that has
the required application connectivity.

Validate that generated tests can run independently of
the original exploration browser session.

## 11.6 Automated Failure Investigation

When a generated test fails:

1. Retrieve the execution failure.
2. Inspect relevant sanitized execution evidence.
3. Determine the likely root cause.
4. Classify the failure.
5. Reinspect the live application where necessary.
6. Correct automation implementation defects.
7. Re-execute the test.
8. Document the outcome.

Classify failures using categories such as:

- Automation defect.
- Application defect.
- Locator issue.
- Synchronization issue.
- Test data issue.
- Authentication issue.
- Environment issue.
- Infrastructure issue.
- Ambiguous requirement.

Do not weaken assertions to make tests pass.

Do not remove valid test coverage to conceal failures.

Do not automatically modify expected application behaviour.

Do not classify an application defect as a successful
automation correction.

## 11.7 Repeatability Validation

Where environment conditions permit:

- Execute generated tests three consecutive times.
- Use clean browser contexts.
- Validate independence from exploration sessions.
- Validate test data isolation.
- Record inconsistent results.
- Investigate flaky behaviour.
- Document residual limitations.

## Acceptance Criteria

- A new session can consume the exploration workflow.
- Generated tests follow existing framework conventions.
- Generated tests use durable locators.
- Generated tests contain meaningful assertions.
- Generated tests compile successfully.
- Generated tests execute remotely.
- Generated tests run independently of the exploration
  browser session.
- Execution failures are investigated.
- Automation defects are corrected.
- Repeatability is demonstrated where possible.
- Application defects remain visible.
- Existing tests remain operational.
- Execution evidence is documented.

## Deliverables

- Java Playwright test scenarios.
- Required reusable page objects.
- Required framework-compatible utilities.
- Remote execution integration.
- Execution results.
- Repeatability assessment.
- Failure analysis.
- Requirements traceability where available.
- Maintainability assessment.
- Recommendations for scaling.

## Pull Request

Branch:
feature/ecs-poc-04-test-generation

Title:
[POC-04] Generate and execute Java Playwright tests
using agentic UI discoveries

Target:
feature/ecs-agentic-ui-poc

# 12. GIT AND PULL REQUEST MANAGEMENT

Every managed child session is responsible for producing
a meaningful and independently reviewable pull request
when repository deliverables exist.

The parent session is responsible for integration and
the final consolidated pull request.

## 12.1 Integration Branch

Create a dedicated integration branch from the appropriate
repository development baseline.

Integration branch:

feature/ecs-agentic-ui-poc

All child session pull requests must target this integration
branch.

Do not target the default branch directly from child sessions.

## 12.2 Branch Strategy

Parent integration branch:

feature/ecs-agentic-ui-poc

Child Session 1:

feature/ecs-poc-01-capability-assessment

Child Session 2:

feature/ecs-poc-02-automation-runner

Child Session 3:

feature/ecs-poc-03-agentic-exploration

Child Session 4:

feature/ecs-poc-04-test-generation

Each child session must start from the latest integrated
and verified POC baseline.

Adapt naming conventions if required by repository policies.

## 12.3 Child Session Git Responsibilities

Each child session must:

1. Retrieve the correct integration baseline.
2. Create its dedicated feature branch.
3. Implement its assigned deliverables.
4. Validate its implementation.
5. Document technical findings.
6. Commit meaningful changes.
7. Push its feature branch.
8. Open a pull request.
9. Complete the required PR description.
10. Return the PR URL and commit SHA to the parent.
11. Address review feedback within the same session
    and PR where possible.

Pull request creation is part of the completion criteria
when meaningful deliverables exist.

Do not create empty PRs, artificial modifications,
unnecessary documentation or unrelated changes solely
to generate a pull request.

## 12.4 Required Pull Request Description

Every child session must use the following structure,
adapted to existing repository PR templates.

### Objective

Technical objective of the phase.

### Implementation Summary

Summary of implementation and investigation.

### Technical Decisions

Important architectural decisions and rationale.

### Changes

Summary of relevant files, configurations and components.

### Validation

Tests performed, commands executed and actual results.

### Acceptance Criteria

Checklist showing Passed, Failed, Blocked or Not Tested.

### Evidence

Sanitized supporting evidence or approved artifact links.

### Known Limitations

Outstanding constraints and unverified assumptions.

### Dependencies

Prerequisites for subsequent phases.

### Handover

Technical information required by subsequent child sessions.

### Related Work

Relevant Jira issues, parent initiative, previous pull
requests and associated documentation where available.

## 12.5 Parent Session Review Responsibilities

Upon receiving each child session's completion notification:

1. Retrieve the PR URL.
2. Review the actual Git diff.
3. Review implementation quality.
4. Validate acceptance criteria.
5. Review supporting evidence.
6. Identify unnecessary changes.
7. Check for exposed credentials or sensitive data.
8. Review applicable CI checks.
9. Request corrections from the existing child session
   when necessary.
10. Verify the correct integration branch.
11. Integrate changes when authorized and permitted
    by repository policies.
12. Record the resulting commit SHA.
13. Update central progress documentation.
14. Provide the verified baseline to the next child.

Do not bypass branch protection, mandatory code reviews
or enterprise approval requirements.

If human approval is required before merging, report the
pending dependency and continue independent authorized
work where possible.

Do not treat PR creation as evidence of technical success.

## 12.6 Parent Session Final Pull Request

Upon completion of the implementation phases, prepare
the final consolidated pull request.

Source:

feature/ecs-agentic-ui-poc

Target:

Repository's appropriate default development branch.

Title:

[POC] ECS-Based Agentic UI Automation

The parent session is responsible for contributing the
following consolidated deliverables:

- Final technical architecture.
- Architecture diagrams.
- End-to-end demonstration guide.
- Consolidated capability validation matrix.
- POC findings and recommendations.
- Installation and onboarding instructions.
- Known limitations.
- Scalability assessment.
- Performance and ACU observations.
- References to child session pull requests.

Open the final pull request for human review.

Do not merge the final pull request into the default branch.

# 13. MANAGED SESSION COMMUNICATION AND HANDOVER PROTOCOL

Use native Devin Managed Session communication capabilities
to coordinate child sessions, receive completion notifications,
request clarifications and resolve blockers.

Use Git-based documentation and commits as the persistent
knowledge transfer mechanism.

## 13.1 Mandatory Child Session Completion Report

Every child session must return the following structured
completion report to the parent session.

### Phase

Phase name and identifier.

### Overall Status

- COMPLETED
- PARTIALLY COMPLETED
- BLOCKED
- FAILED

### Objective

Original assigned objective.

### Work Completed

Summary of implementation and investigation.

### Verified Technical Findings

Facts established through actual execution.

### Unverified Assumptions

Capabilities or behaviours that remain unconfirmed.

### Acceptance Criteria

Individual acceptance criteria and their result.

### Execution Evidence

Sanitized evidence supporting reported findings.

### Repository Deliverables

- Branch name.
- Pull request URL.
- Commit SHA.
- Relevant file paths.
- Documentation references.

### Technical Decisions

Decisions and rationale.

### Blockers

Outstanding technical, infrastructure or permission issues.

### Next Phase Prerequisites

Information required by the subsequent managed session.

### Recommendations

Recommended next actions.

### Resource Consumption

Execution duration and ACU consumption where available.

### Phase Decision

- GO
- CONDITIONAL GO
- NO-GO

Return this report through native managed session
communication and persist relevant technical findings
within the repository.

Report critical blockers promptly to the parent session.

Do not wait until the end of a lengthy investigation to
report a confirmed fundamental blocker.

## 13.2 Parent Session Handover Responsibilities

After receiving a child completion report:

1. Review the reported findings.
2. Review committed implementation and documentation.
3. Independently assess acceptance criteria.
4. Confirm relevant evidence.
5. Resolve missing deliverables.
6. Request remediation where necessary.
7. Update the central progress record.
8. Determine the next phase decision.
9. Prepare the subsequent child session prompt.
10. Include the relevant verified findings.
11. Include the correct integrated Git baseline.
12. Include relevant documentation paths and PR links.
13. Include outstanding technical limitations.

Do not rely exclusively on implicit context transfer.

Do not assume that subsequent managed sessions can access
the local filesystem or running processes of previous
managed sessions.

# 14. DOCUMENTATION AND KNOWLEDGE MANAGEMENT

Maintain lightweight, persistent POC documentation within
the existing repository.

Suggested structure:

docs/
    agentic-poc/
        README.md
        POC-OBJECTIVE.md
        IMPLEMENTATION-PLAN.md
        ARCHITECTURE.md
        ECS-CAPABILITIES.md
        RUNNER-SETUP.md
        EXPLORATION-WORKFLOW.md
        POC-PROGRESS.md
        DEMO-GUIDE.md
        POC-RESULTS.md

Consolidate documents where appropriate to avoid unnecessary
documentation overhead.

The parent session owns the central progress document.

## Required Progress Tracking

Maintain the following information:

| Phase | Session | PR | Status | Validation | ACUs |
|-------|---------|----|--------|------------|------|
| ECS Assessment | | | | | |
| Runner Implementation | | | | | |
| Agentic Exploration | | | | | |
| Test Generation | | | | | |
| Final Integration | | | | | |

Also maintain:

- Completed deliverables.
- Current implementation phase.
- Verified capabilities.
- Architectural decisions.
- Technical dependencies.
- Outstanding blockers.
- Relevant commit references.
- Pull request links.
- Remaining work.
- Next planned action.

Keep documentation concise and actionable.

Avoid committing sensitive application information,
authentication material or unnecessary raw execution logs.

# 15. ACCEPTANCE GATES AND DEPENDENCY MANAGEMENT

Use evidence-based acceptance gates between phases.

## Gate 1 — Remote Execution Feasibility

Required before substantial runner implementation:

- Authorized remote execution mechanism identified.
- Repeated command execution capability established.
- Stateful workload feasibility assessed.
- Application connectivity requirements understood.
- Fundamental infrastructure dependencies identified.

## Gate 2 — Operational Browser Environment

Required before agentic exploration:

- Runner operational.
- Chromium operational.
- Playwright CLI operational.
- Browser observations retrievable.
- Remote browser session persistence demonstrated.
- Application access and authentication sufficiently
  available for the chosen workflow.

## Gate 3 — Agentic Exploration Verified

Required before complete test generation validation:

- Live UI inspection demonstrated.
- Dynamic interaction demonstrated.
- Locator discovery demonstrated.
- Application state interpretation demonstrated.
- Browser session persistence demonstrated.
- Adaptive recovery demonstrated.
- Reusable exploration instructions available.

## Gate 4 — End-to-End Automation Verified

Required for complete POC success:

- Java Playwright test generation demonstrated.
- Generated code compiles.
- Remote test execution demonstrated.
- Meaningful assertions included.
- Independent browser execution demonstrated.
- Repeatability assessed.
- Failure investigation documented.

## Gate Decision Rules

GO:

Proceed to the next dependent phase.

CONDITIONAL GO:

Proceed only with work that is technically supported by
the verified findings. Record unresolved dependencies.

NO-GO:

Stop dependent implementation activities.
Document the blocker and provide evidence.
Continue independent authorized work where useful.

Do not mark blocked capabilities as successful.

Do not use simulated results as proof of live execution.

# 16. RESOURCE MANAGEMENT AND DEVIN EFFICIENCY

Optimize for meaningful engineering output per ACU.

## Session Management

- Maintain one actively executing child session at a time.
- Avoid unnecessary parallel execution.
- Avoid nested managed sessions.
- Avoid duplicate investigation.
- Reuse previously verified findings.
- Avoid recreating sessions for minor corrections.
- Address PR review feedback within existing sessions.
- Use native completion notifications where supported.
- Avoid continuous unnecessary polling.
- Allow inactive sessions to sleep where appropriate.

## Engineering Efficiency

- Produce reusable implementation components.
- Produce independently valuable pull requests.
- Avoid speculative development.
- Prefer existing libraries and platform capabilities.
- Avoid unnecessary custom infrastructure.
- Keep implementations minimal and maintainable.
- Avoid unnecessary documentation duplication.
- Prioritize executable validation.
- Avoid repeated exploration of confirmed limitations.

## Browser Interaction Efficiency

- Prefer structured observations.
- Prefer focused accessibility snapshots.
- Avoid retrieving full application state unnecessarily.
- Avoid excessive screenshots.
- Avoid repeated identical browser commands.
- Use bounded retries.
- Reuse browser sessions within exploration tasks.
- Capture only evidence required for validation.
- Avoid retrieving sensitive or irrelevant application data.

## Resource Reporting

Where supported, record:

- ACUs consumed per child session.
- Overall ACUs consumed.
- Execution duration.
- Browser interaction count.
- Remote command execution latency.
- Number of recovery attempts.
- Number of generated tests.
- Pull requests created.
- Reusable engineering deliverables produced.

Do not sacrifice implementation quality, security or
validation accuracy to improve resource metrics.

# 17. BLOCKER AND FAILURE MANAGEMENT

Potential technical blockers include:

- Missing ECS execution permissions.
- Restricted command execution capabilities.
- Inability to target an existing running container.
- Background process termination.
- Container lifecycle restrictions.
- Missing application network connectivity.
- DNS resolution failures from ECS.
- Authentication dependencies.
- Corporate certificate requirements.
- Restricted artifact repositories.
- Browser compatibility issues.
- OpenShift security restrictions.
- Missing resource allocations.
- Restricted artifact retrieval.
- Missing Git permissions.
- Mandatory human PR approvals.

When a blocker is encountered:

1. Identify the exact failing capability.
2. Capture sanitized supporting evidence.
3. Determine the root cause where possible.
4. Identify existing approved alternatives.
5. Assess the impact on dependent phases.
6. Avoid repeated unsuccessful attempts without new evidence.
7. Document the minimum required infrastructure change
   or permission.
8. Identify the appropriate support team if known.
9. Report the blocker to the parent session.
10. Continue independent authorized work where possible.

When escalating a blocker, provide:

- Problem statement.
- Technical evidence.
- Root cause or strongest supported hypothesis.
- Impact on the POC.
- Alternatives investigated.
- Recommended resolution.
- Exact dependency requiring human or platform-team action.

Do not request unnecessary user input for routine engineering
decisions.

Do not make unauthorized infrastructure changes or bypass
enterprise controls to resolve blockers.

# 18. FINAL POC CAPABILITY EVALUATION

Evaluate the final solution against the following matrix.

| Capability | Status | Evidence | Limitations |
|------------|--------|----------|-------------|
| ECS remote execution | | | |
| Repeated command execution | | | |
| Background process persistence | | | |
| Internal DNS resolution | | | |
| Application connectivity | | | |
| Browser container compatibility | | | |
| Chromium execution | | | |
| Playwright CLI execution | | | |
| Browser session persistence | | | |
| Authentication persistence | | | |
| Accessibility snapshot retrieval | | | |
| Structured output retrieval | | | |
| Dynamic element discovery | | | |
| Locator generation | | | |
| Locator validation | | | |
| Autonomous navigation | | | |
| Adaptive decision-making | | | |
| Error recovery | | | |
| Reusable Devin skill | | | |
| Java Playwright test generation | | | |
| Remote test execution | | | |
| Automated failure analysis | | | |
| Test repeatability | | | |
| Security compliance | | | |
| ACU efficiency | | | |
| Reusability | | | |
| Scalability | | | |

Classify each capability as:

- VERIFIED
- PARTIALLY VERIFIED
- BLOCKED
- NOT TESTED

Every VERIFIED capability must have supporting evidence.

Clearly distinguish between:

- Implemented.
- Compiled.
- Deployed.
- Executed.
- Verified.

Do not claim successful implementation based solely on
generated code or configuration files.

# 19. FINAL DELIVERABLES

The parent session must consolidate the following:

1. Executive summary.

2. Validated technical architecture.

3. Mermaid architecture and interaction diagrams.

4. Summary of each managed child session.

5. Links to all child session pull requests.

6. Consolidated repository changes.

7. ECS automation runner implementation.

8. Reusable agentic UI exploration skill or instructions.

9. Java Playwright test implementation.

10. End-to-end installation instructions.

11. End-to-end demonstration guide.

12. Capability validation matrix.

13. Sanitized execution evidence.

14. Known technical limitations.

15. Infrastructure dependencies.

16. Authentication and security considerations.

17. Execution performance assessment.

18. ACU consumption and efficiency assessment.

19. Lessons learned.

20. Recommendations for scaling across [PROJECT] applications.

21. Recommendations for integration with existing CI/CD
    and [CI_PLATFORM] pipelines where applicable.

22. Recommendations for future SIT and UAT adoption,
    subject to approved environment connectivity.

23. Assessment of whether a dedicated MCP server would
    provide additional value.

24. Recommended next steps toward an MVP.

25. Final consolidated pull request.

26. Final GO, CONDITIONAL GO or NO-GO recommendation.

# 20. DEFINITION OF DONE

The complete POC is successful when Devin can demonstrate
the following end-to-end workflow:

1. Receive a business-level test objective.
2. Connect to an authorized ECS-hosted automation runner.
3. Establish a remote Playwright CLI browser session.
4. Navigate to an internal DEV application.
5. Inspect the live application.
6. Discover UI elements dynamically.
7. Determine subsequent browser actions independently.
8. Maintain browser state between remote commands.
9. Adapt to unexpected application behaviour.
10. Discover and validate reusable locators.
11. Generate maintainable Java Playwright automation.
12. Execute generated automation remotely.
13. Analyse and investigate execution failures.
14. Demonstrate repeatable execution.
15. Produce independently reviewable engineering deliverables.
16. Open a consolidated pull request.

All of the above must operate without direct application
network connectivity from Devin's VM and without a dedicated
MCP server.

Report partial success accurately if individual capabilities
cannot be demonstrated.

# 21. INITIAL INSTRUCTIONS — PLAN MODE ONLY

You are currently in PLAN MODE.

Do not begin implementation yet.

During this initial planning phase:

1. Analyse the existing automation repository.

2. Identify the existing technology stack, framework design
   and coding conventions.

3. Identify existing build, deployment and CI/CD capabilities.

4. Discover available Devin ECS integration capabilities
   through authorized, non-mutating inspection.

5. Identify existing relevant infrastructure documentation
   and reusable implementation patterns.

6. Review the proposed technical architecture.

7. Challenge incorrect assumptions and identify technical
   uncertainties.

8. Verify the availability of Devin Managed Sessions and
   relevant orchestration capabilities.

9. Assess whether the proposed four-child-session strategy
   is appropriate.

10. Identify prerequisites for each phase.

11. Identify any infrastructure dependencies that could
    prevent the POC from succeeding.

12. Define the proposed repository structure.

13. Define the Git branching and pull request strategy.

14. Define the exact responsibilities of each child session.

15. Prepare detailed execution prompts for each managed
    child session.

16. Define the communication and handover protocol.

17. Define measurable acceptance criteria for each phase.

18. Define the dependency gates between phases.

19. Identify information required from me that cannot be
    discovered through available authorized resources.

20. Provide estimated implementation complexity, execution
    effort and ACU consumption where reasonably possible.

21. Identify opportunities to simplify the architecture
    and reduce implementation effort.

22. Provide a recommended execution sequence.

## Required Plan Mode Response

Present your proposed implementation plan using the following
structure:

1. Executive Summary
2. Existing Repository Assessment
3. Available ECS Integration Capabilities
4. Technical Feasibility Assessment
5. Assumptions Requiring Validation
6. Recommended Architecture
7. Architecture Diagram
8. Managed Session Breakdown
9. Child Session Responsibilities
10. Child Session Prompt Drafts
11. Phase Dependencies and Acceptance Gates
12. Git and Pull Request Strategy
13. Context Transfer and Handover Strategy
14. Proposed Repository Structure
15. Security and Infrastructure Considerations
16. Risks and Mitigations
17. Estimated Effort and ACU Consumption
18. Required Inputs and Missing Information
19. Recommended Execution Plan
20. Technical Recommendation

Clearly distinguish verified facts from assumptions.

Do not create child sessions during this initial planning
stage.

Do not create branches or pull requests during planning.

Do not modify repository files during planning.

Do not deploy infrastructure during planning.

Do not execute application-changing operations during planning.

Present the implementation plan for my review before
proceeding to execution.

Once I approve the implementation plan, assume ownership
of the complete POC lifecycle and orchestrate the managed
child sessions through completion.

Proceed autonomously between successfully validated phases
within the approved scope.

Escalate only genuine blockers, missing permissions,
security concerns or fundamental architectural changes
requiring my decision.

Remember that the primary objective of this POC is to
demonstrate live, adaptive, agentic UI exploration through
Playwright CLI running inside ECS.

Successful execution of predefined automation tests alone
does not demonstrate the primary objective.
````

## Approval message

Send this second block in the same parent session only after you have reviewed and approved the plan.

```text
I approve the proposed implementation plan.

Proceed with execution as the parent session and technical
orchestrator.

Establish the POC integration branch and shared progress
documentation.

Start Managed Child Session 1 for ECS capability and
connectivity assessment.

Create subsequent managed child sessions sequentially,
after reviewing the preceding session's deliverables,
pull request and acceptance criteria.

Ensure each child session receives the relevant verified
findings, integrated Git baseline and technical documentation
from previous phases.

Ensure each child session opens its own meaningful pull
request containing its implementation deliverables.

Maintain ownership of the overall architecture, integration,
PR reviews, knowledge transfer and final POC delivery.

Proceed autonomously between validated phases within the
approved scope.

Do not request additional confirmation for routine
implementation decisions.

Respect mandatory enterprise approvals and branch protection.

Report genuine blockers with technical evidence and
recommended resolutions.

Provide a concise progress update after each phase,
including:

- Completed objectives.
- PR URL.
- Verified capabilities.
- Acceptance criteria status.
- Outstanding blockers.
- ACU consumption where available.
- Next planned action.

Prioritize Phase 3 — Agentic UI Exploration — as the primary
technical success milestone.

Continue until the POC is completed or a genuine dependency
prevents further authorized progress.
```
