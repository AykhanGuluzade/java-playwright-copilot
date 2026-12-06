# Objective: Reverse-Engineer Existing API Testing Frameworks and Create a Reusable Engineering Skill

## Role

Act as a Senior Test Automation Architect and Software Engineer specializing in API testing frameworks, enterprise microservices, authentication, CI/CD integration, and agentic software engineering.

## Objective

Analyze the selected repositories containing existing API testing frameworks and create a comprehensive, reusable `SKILL.md` that enables an AI coding agent to design, implement, configure, execute, troubleshoot, and maintain equivalent API testing frameworks in other OMC repositories.

The skill must be implementation-oriented, technically detailed, and grounded in actual repository evidence rather than generic API testing recommendations.

## Repositories to Analyze

- [Repository 1]
- [Repository 2]
- [Repository 3]

## Phase 1: Repository Discovery

Analyze each repository independently and identify:

- Programming languages and technology stacks.
- API testing libraries and frameworks.
- Build tools and dependency management.
- Framework architecture and directory structure.
- Test execution entry points.
- Shared libraries and internal enterprise dependencies.
- Configuration files and environment-specific settings.
- Authentication and authorization mechanisms.
- CI/CD integration.
- Test data management.
- Reporting and logging mechanisms.
- Supporting documentation.

Trace actual implementation flows across classes, methods, configuration files, and dependencies.

Do not rely exclusively on README files.

## Phase 2: Deep Technical Analysis

### 2.1 Framework Architecture

Identify and document:

- Base test classes.
- API client abstractions.
- Request and response specifications.
- HTTP client configuration.
- Reusable utilities and helper classes.
- Request builders and payload factories.
- Serialization and deserialization.
- DTOs, models, and POJOs.
- Assertion mechanisms.
- Test lifecycle management.
- Dependency injection, where applicable.
- Parallel execution and thread safety.
- Framework extension points.

Explain how these components interact during test execution.

### 2.2 Authentication and Authorization

Perform a detailed investigation of authentication mechanisms used by each framework.

Identify, where applicable:

- OAuth 2.0 and token acquisition.
- JWT authentication.
- Bearer tokens.
- Basic authentication.
- API keys.
- Service accounts.
- Mutual TLS and client certificates.
- Enterprise-specific authentication libraries.
- SSO dependencies.
- Required HTTP headers.
- Token generation, caching, expiration, and refresh.
- Credential resolution.
- Certificate and truststore configuration.
- Environment-specific authentication differences.
- Role-based authorization and permission requirements.

Trace the complete authentication flow from framework initialization to an authenticated API request.

Document:

- Required dependencies.
- Relevant classes and methods.
- Required configuration properties.
- Required environment variables.
- Authentication endpoint configuration.
- How credentials are securely obtained.
- How authentication is incorporated into API requests.
- Common authentication failures and troubleshooting procedures.

Provide sanitized, implementation-ready code examples.

Never expose actual credentials, tokens, private keys, passwords, or other sensitive information.

### 2.3 Environment and Infrastructure Configuration

Investigate:

- Environment selection mechanisms.
- Base URLs and endpoint resolution.
- Development, QA, UAT, and other supported environments.
- Corporate proxy configuration.
- DNS and network connectivity requirements.
- SSL/TLS configuration.
- Certificate validation.
- Truststores and keystores.
- Connection and request timeouts.
- Internal artifact repositories.
- Configuration precedence.
- Secrets management.
- Local, cloud agent, and CI/CD execution differences.

Identify prerequisites necessary for successful test execution within the Citi infrastructure.

Clearly distinguish between framework implementation issues and infrastructure or access limitations.

### 2.4 API Test Implementation

Analyze existing tests and identify patterns for:

- GET, POST, PUT, PATCH, and DELETE requests.
- Request payload construction.
- Response status validation.
- Response body validation.
- Header validation.
- JSON schema validation.
- Positive and negative scenarios.
- Authentication and authorization testing.
- Boundary value testing.
- Parameterized and data-driven testing.
- Multi-step API workflows.
- Asynchronous operations and polling.
- Error response validation.
- Test data creation and cleanup.
- Idempotency and repeatability.
- Mocking and service virtualization, where applicable.

Extract representative examples that demonstrate the recommended implementation approach.

### 2.5 Test Execution and Reporting

Document:

- How to build the framework.
- How to execute all tests.
- How to execute individual tests.
- How to execute tagged or grouped tests.
- How to select target environments.
- Required runtime parameters.
- Test runner configuration.
- Parallel execution.
- Retry mechanisms.
- Logging.
- Report generation.
- Failure diagnostics.
- CI/CD pipeline integration.
- Quality gates, where applicable.

Provide exact commands based on the analyzed repositories.

## Phase 3: Cross-Repository Comparison

Compare the frameworks across all selected repositories.

Identify:

- Common implementation patterns.
- Repository-specific implementations.
- Shared OMC or enterprise dependencies.
- Differences in authentication mechanisms.
- Differences in configuration management.
- Architectural inconsistencies.
- Reusable components.
- Strong engineering practices.
- Legacy implementations and technical debt.
- Potential security or maintainability concerns.

Classify discovered patterns into:

1. Mandatory enterprise or OMC requirements.
2. Recommended common framework patterns.
3. Optional capabilities.
4. Application-specific implementations.
5. Patterns that should not be replicated.

Do not assume that a pattern is recommended simply because it exists in multiple repositories.

Where implementations conflict, explain the trade-offs and recommend an approach supported by repository evidence.

## Phase 4: Create the Reusable Skill

Create a comprehensive agent skill using the following structure:

- `api-testing-framework/SKILL.md`
- `api-testing-framework/references/architecture.md`
- `api-testing-framework/references/authentication.md`
- `api-testing-framework/references/configuration.md`
- `api-testing-framework/references/test-implementation.md`
- `api-testing-framework/references/execution-and-cicd.md`
- `api-testing-framework/references/troubleshooting.md`
- `api-testing-framework/references/repository-evidence.md`
- `api-testing-framework/examples/`
- `api-testing-framework/templates/`

The main `SKILL.md` must contain:

1. Skill name and description.
2. When the skill should be activated.
3. Required inputs and prerequisites.
4. Target repository discovery workflow.
5. Framework technology selection guidance.
6. Step-by-step framework implementation instructions.
7. Authentication implementation workflow.
8. Environment configuration workflow.
9. Test generation and implementation workflow.
10. Validation and execution workflow.
11. Troubleshooting decision workflow.
12. Security requirements and constraints.
13. Definition of done.
14. Instructions for loading supporting reference files.

The skill must instruct the consuming AI agent how to adapt the framework to a new repository rather than blindly copy existing implementations.

### Implementation Templates

Provide reusable, sanitized templates for applicable components, including:

- Build and dependency configuration.
- Framework directory structure.
- Base test class.
- API client.
- Authentication provider.
- Token manager.
- Request specification.
- Environment configuration manager.
- Request and response models.
- Test data factory.
- Positive API test.
- Negative API test.
- Authenticated API test.
- Test runner configuration.
- Logging configuration.
- CI/CD pipeline configuration.

Use the actual technologies discovered during repository analysis.

## Phase 5: Evidence and Traceability

Every important technical recommendation must be traceable to its source.

Include:

- Repository name.
- File path.
- Class or method name.
- Relevant configuration property.
- Dependency name and version, where available.
- Explanation of how the evidence supports the recommendation.

Clearly label findings as:

- VERIFIED: Directly confirmed from repository code or configuration.
- INFERRED: Reasonably inferred but not explicitly confirmed.
- UNVERIFIED: Requires additional access or confirmation.
- RECOMMENDED: An architectural improvement rather than an existing implementation.

Never invent internal dependencies, authentication endpoints, configuration values, or infrastructure requirements.

## Phase 6: Skill Validation

Evaluate whether an independent AI coding agent, without access to the original analyzed repositories, could use the generated skill to:

1. Understand the required framework architecture.
2. Initialize a framework in a new OMC repository.
3. Configure the required dependencies.
4. Implement authentication.
5. Configure target environments.
6. Create authenticated API requests.
7. Implement positive and negative API tests.
8. Execute tests locally and through CI/CD.
9. Diagnose authentication, configuration, and connectivity failures.
10. Extend the framework for additional APIs.

Identify and resolve documentation gaps wherever repository evidence permits.

If runtime execution is blocked by corporate networking, DNS, authentication, or infrastructure restrictions, explicitly document the limitation and distinguish static verification from runtime verification.

## Constraints

- Do not modify the source repositories.
- Do not expose sensitive information.
- Do not hardcode credentials.
- Do not disable security controls as a default solution.
- Do not introduce dependencies without justification.
- Prefer reusable and maintainable architectural patterns.
- Separate enterprise-specific requirements from generic API testing practices.
- Avoid generic documentation that does not provide actionable implementation instructions.
- Use progressive disclosure to keep the main SKILL.md focused and supporting references comprehensive.

## Plan Mode Instructions

For now, produce a detailed execution plan only. Do not begin implementation or create files until the plan is approved.

The plan must include:

1. Repository exploration strategy.
2. Technical analysis checklist.
3. Authentication discovery strategy.
4. Cross-repository comparison methodology.
5. Proposed skill and reference file structure.
6. Expected implementation templates.
7. Evidence collection and traceability strategy.
8. Validation methodology.
9. Required repository and infrastructure access.
10. Risks, assumptions, and potential blockers.
11. Acceptance criteria for the completed skill.
12. Execution phases and deliverables.

The final objective is to create an authoritative, reusable OMC API Testing Framework Engineering Skill that can be consumed by AI coding agents to establish consistent API testing capabilities across multiple repositories.
