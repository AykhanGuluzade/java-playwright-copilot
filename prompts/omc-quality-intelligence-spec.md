# OMC Quality Intelligence Platform

**Implementation specification for Devin · v1.0 · 19 December 2026**  
**Initial mode** — Plan only. **First milestone** — Prove that the dashboard can reconcile Jira delivery status with FAST execution evidence for one application and one build.

**Coverage decision.** FAST supplies scenario executions. The approved API inventory supplies the denominator. Reviewed scenario mappings connect the two. See [section 8.4](#coverage-model) for the five CSVs, a worked example and the limits of execution data.

**Reading guide.** The parent should read the full specification. Assign implementers sections 4–7 for architecture and integration, sections 8–10 for metrics and service contracts, and sections 11–14 for delivery and verification.

## 1. Instructions for the parent Devin

Read this file before proposing work. It is a planning brief for a new application. If you are reading this inside a prompt library or a Playwright framework repository, treat that repository as reference material. Confirm the target application repository before implementation.

### First response

Stay in Plan Mode. Do not edit files, launch child sessions, open PRs, call live systems or deploy during planning. Inspect available, authorized repository material and the ten image files in section 5. Summarize what you could verify. Name anything you could not inspect. Do not infer visual details from filenames.

Return one reviewable plan with these items.

1. **Decisions.** Separate confirmed requirements, proposed defaults, missing evidence and decisions needed from the owner. Identify any existing code or organizational conventions worth reusing.
2. **Design.** Show the data flow, module boundaries, schema and keys, API contracts, role checks, metric definitions and expected failure behavior. Explain how to correlate Jira and FAST without double counting.
3. **Delivery.** Give a dependency-ordered set of small PRs. For each, name the owner session, branch base, file boundaries, deliverable, tests, acceptance criteria and blockers. Show which two tasks could safely overlap.
4. **Visual review.** List the images actually opened and map each to screens and reusable components. Distinguish screenshot behavior from additions in this specification.
5. **Validation.** Walk through the worked example in section 9. Identify which outputs can be shown before live access is available.
6. **Stop for approval.** Present the proposed first implementation task. Wait for explicit approval before implementing the agreed plan.

### Short Plan Mode command

Copy this block if the package has been extracted at the target repository root. Adjust the path if the file was placed elsewhere.

```text
Read docs/omc-quality-intelligence-spec.md and visually inspect its 10 UI references. Act as parent Devin. Plan a Jira + FAST MVP, contracts, risks, tests and small managed sessions with at most two concurrent children. Report inaccessible inputs. Plan only. Wait for approval before coding or creating sessions.
```

## 2. Product decisions and boundaries

The dashboard should let an automation lead answer three questions in one review. What did teams say they completed? Which tests actually ran for the target build? Where is the evidence missing, stale or failing?

| Known context | Design consequence |
| --- | --- |
| OMC has more than 200 repositories, many microservices and external tools. The initial scope contains 75 APIs. | Track applications, repositories, APIs, UI areas and external dependencies independently. The initial estimate is editable. A repository count cannot serve as the API denominator. |
| Rest Assured tests live in the owning API repositories. Playwright tests live in a separate automation repository. | Preserve these locations. Store links and stable identifiers in the dashboard. A single UI suite may cover several applications. |
| Jira Cloud tracks delivery and defects. FAST receives feature-file scenario executions for all API components and exposes a REST API. It does not supply coverage. | Start with read-only ingestion. Calculate coverage independently using section 8.4. Reuse existing test reporting. |
| Zephyr Enterprise is a separate platform. A transition to Octane is planned for 2027. | Keep external manual case references independent of the tool. Allow later remapping. Defer native test management connectors until the migration contract is available. |
| Devin has dev OpenShift/ECS access and no UAT access. SIT access is unconfirmed. | Keep execution authority separate from evidence visibility. Verify dev application reachability independently. Do not assign Devin a UAT execution task. |
| The team wants customizable metrics, management visibility and Eirene readiness reviews. | Make formulas, scope, freshness, missing evidence, thresholds and drill-down records visible. Eirene criteria require owner confirmation. |

**Proposed baseline.** One monorepo with a modular Spring Boot backend, React and TypeScript frontend, PostgreSQL, Lightspeed CI/CD and OpenShift deployment. Prefer the approved internal starter and build tooling. Confirm whether the delivery platform allows two deployables in one repository. If separate repositories are required, publish the same versioned API contract to both builds.

**Out of scope for the MVP.** Test execution, auto-remediation, ticket updates, credentials for end-user environments, source repository scans, deployment enforcement and replacement of Jira, FAST or test management. Release authority remains with the existing delivery process. Treat the prototype as a visual reference. Its manual data entry and example numbers do not establish production behavior.

### Milestones

| Milestone | Outcome and exit condition |
| --- | --- |
| M0 · Evidence pilot | One synthetic application, one matching Jira task and one FAST run travel through ingestion, persistence, API, overview and evidence drawer. A second import makes no duplicate records. |
| M1 · Operational MVP | Pilot with permitted source data. Deliver CSV scope and scenario mapping imports, source health, overview, inventory, coverage, backlog, issues, build-specific readiness, a constrained custom metric editor, filters and exports. Complete the launch tests in section 13. A fixture-only demo must remain visibly labelled. |
| M2 · Planning and scale | Add full traceability editing, reusable templates, strategy decisions, extended bulk imports, snapshot comparison, additional metric families and controlled onboarding across teams. |
| M3 · Optional integrations | Assess automatic GitHub/OpenAPI inventory refresh, Lightspeed deployment events, Octane, and approved AI productivity data independently. Reuse the same IDs and interface boundaries. |

## 3. Roles and primary workflows

Roles are proposals for mapping to approved identity groups. Apply application-level scope on the server to every query, aggregation, export and source link. A role alone does not grant access to all applications.

| Role | Capabilities within assigned scope |
| --- | --- |
| Viewer / manager | Review metrics, definitions, history and permitted evidence. Export permitted summaries. |
| Automation lead | Maintain mappings, scope and planning records, resolve ambiguous links, draft and publish versioned metrics. |
| Release reviewer | Review build evidence, record owner-approved exceptions and sign-off references if permitted. Cannot alter imported outcomes. |
| Platform administrator | Manage source configuration references, schedules, access mappings, retry jobs and operational diagnostics. |
| Ingestion service | Read approved source scopes and update ingestion tables through designated jobs. No interactive UI access. |

**Weekly review.** Select application group and date range. Open API coverage to see denominators and gaps. Filter the backlog for completed items lacking execution evidence. Open the corresponding Jira work item and FAST evidence, or assign the mapping gap to an owner.

**Build review.** Select an application and immutable build or an approved release manifest. Review local-loop, Dev, SIT and UAT gate rows. Select a failed gate to see required suites, attempts, report timestamps and blockers. A green result on another build must never satisfy this one.

**New service.** Register the application and its owner, associate repositories and scope items, then map Jira selectors and FAST projects/suites. Preview candidate matches and conflicts. Publish an effective-dated mapping after review. Show historical remapping effects before a backfill.

**Metric creation.** Select an approved dataset, grouping, scope, time window and calculation. Preview the result with numerator, denominator, excluded records and missing data. Publish a version and place it on a dashboard. Changes must be reviewable and reversible.

## 4. Architecture and ownership

```mermaid
flowchart TD
    J[Jira Cloud] --> A[Jira adapter]
    F[FAST] --> B[FAST adapter]
    A --> C[Normalize and reconcile]
    B --> C
    M[Mappings and scope] --> C
    C --> D[(PostgreSQL)]
    D --> E[Metrics and readiness]
    E --> G[Spring Boot API]
    G --> H[React dashboard]
    H --> I[Permitted evidence links]
```

The API serves local read models. Loading a dashboard must not trigger remote source calls. Schedulers and manual refresh requests use the same job path. Begin with an in-process scheduler and database-backed job leases. Split workers only when load, deployment rules or access boundaries justify it.

| Proposed location | Responsibility |
| --- | --- |
| `backend/` | Java, Spring Boot, Maven wrapper if supported, domain services, adapters, scheduling, REST endpoints and tests. Keep integration-specific DTOs inside each adapter. |
| `backend/src/main/resources/db/migration/` | Append-only versioned migrations. Use one migration owner for each integration batch. |
| `frontend/` | React, TypeScript, routing, query state, accessible charts, filters, tables, forms and generated or typed API client. |
| `contracts/` | Versioned OpenAPI definition, normalized schemas, sanitized fixtures and compatibility tests. |
| `deploy/` | Approved container, Helm or equivalent deployment definitions and environment overlays. No secrets. |
| `docs/` | Architecture decisions, screen references, metric catalog, source mappings, operational runbook and milestone handoffs. |

Backend modules should cover catalog, Jira, FAST, reconciliation, ingestion, execution, metrics, readiness, access and audit. Keep common identifiers and time handling small. Prevent direct dependencies between third-party DTOs and UI responses. Prefer a single database with explicit service ownership of writes.

## 5. Screen references and interaction requirements

The [original prompt and screenshot gallery](https://github.com/AykhanGuluzade/java-playwright-copilot/blob/4f30c6245875494befdd4291c4a42a1271270173/prompts/omc-quality-intelligence-plan-mode.md) provides a fallback when only the Markdown file is available. Prefer the packaged JPEGs below. Paths are relative to this document.

| Screen | Required behavior |
| --- | --- |
| [Overview](./assets/omc-quality-intelligence/automation-overview.jpg) | Show registered repositories, API coverage, UI coverage, unresolved issues, trend, inventory distribution and gates. Add data freshness and a visible scope selector. Each number opens the underlying records. |
| [Strategy](./assets/omc-quality-intelligence/strategy.jpg) | Group objectives by API, UI, contract, local loop, agentic testing and readiness. Track owner, decision, notes and Jira references. |
| [Execution backlog](./assets/omc-quality-intelligence/execution-backlog.jpg) | Show Jira delivery states, assignee, priority, due date and links. Add evidence status and filters for blocked or completed-without-evidence items. |
| [Test inventory](./assets/omc-quality-intelligence/test-inventory.jpg) | Show stable test ID, type, area, source repo, owner, implementation status and latest result. Expand to attempts, duration, build, environment, manual references and report link. |
| [Coverage](./assets/omc-quality-intelligence/coverage.jpg) | Toggle API and UI. Display covered, uncovered and unregistered scope separately. Drill into linked tests. Clearly distinguish automation adoption from verified endpoint coverage. |
| [Traceability](./assets/omc-quality-intelligence/traceability.jpg) | Display requirement, manual case, automated checks, execution and linked defect. Expose gaps on every side, including automated-only tests. Support many-to-many links. |
| [Templates](./assets/omc-quality-intelligence/templates.jpg) | Create a draft from a versioned API, UI, contract, local-loop or release review template. Preserve preconditions, assertions, cleanup and evidence expectations. |
| [Repositories](./assets/omc-quality-intelligence/repositories.jpg) | Show application, owner, type, source mappings, linked tests and onboarding state. Flag missing mappings and ownership. |
| [Deployment gates](./assets/omc-quality-intelligence/deployment-gates.jpg) | Show target build, required checks, access, executor, latest eligible result, evidence and exceptions. Keep advisory checks separate. |
| [Defects and risks](./assets/omc-quality-intelligence/defects-risks.jpg) | Display source, severity, owner, environment, age, disposition, mitigation and affected scope. Separate build blockers from wider program risks. |

**New views beyond the screenshots.** Add a metric catalog and editor, dashboard layout settings, application mapping, ingestion health and execution analytics. The analytics view includes pass rate and duration trends by application, environment, suite and build. Display unavailable dimensions as unknown.

**Visual acceptance.** Use the reference sidebar groups, restrained purple accent, light surfaces, compact cards, legible tables and consistent status text. Preserve navigation and information hierarchy. Prioritize desktop review at 1348 × 926 and 1440 × 900. Check keyboard operation, chart text alternatives, focus return, a drawer menu at narrow widths and contained table scrolling at 390 px. During implementation, capture comparable screenshots with deterministic fixtures. Document intentional differences and any inaccessible reference images.

**Interaction contract.** Persist shareable, non-sensitive filters in the URL. Apply time range, application, repository, environment, release and build only where meaningful. Indicate when a card ignores a global filter. Preserve filters on drill-down and back navigation. Support search, column sorting, pagination, safe CSV export, empty states, partial data, access denied and retry. Replace prototype editing controls for source-owned fields with authorized deep links.

## 6. Source contracts and synchronization

### 6.1 Establish capabilities before writing adapters

For each source, collect an approved contract, sanitized sample, supported identity, connectivity from the intended runtime, project scope, rate limits, time zone, paging, retention, update semantics and link format. Record each capability as verified, unavailable or unconfirmed. Use fixture adapters when access is missing. Keep fixtures in a separate profile and data store. Never silently mix them into a live dashboard.

| Source | Read | Do not infer |
| --- | --- | --- |
| Jira Cloud | Configured projects and filters, stable issue IDs, keys, issue type, status/category, assignee or team ID, components, release links, priority, dates and selected custom fields. | A Done issue does not prove automation exists or passed. A Done category may include cancelled work. Define delivered and excluded resolutions per project. |
| FAST | Discover whether projects, suites, test IDs, run and attempt IDs, build, environment, commit, dates, outcomes, durations, report links and change timestamps are exposed. | A REST API alone does not guarantee test-level data, historical lookup, build identity or incremental sync. Do not invent a URL, path, field, authentication scheme or rate limit. |
| Managed catalog | Owner, scope, lifecycle, effective mappings, suite expectations, readiness policy and evidence exceptions. | Unmapped records cannot automatically inherit another application's owner or gate result. |
| Future sources | GitHub for approved inventory and specifications, Lightspeed for deployment identity and timestamps, Octane for case and execution links. | Do not count the same run twice when multiple systems display it. Assign a primary source per fact. |

**Jira proposal.** Use the supported [Jira Cloud issue search API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/) with scoped JQL, a minimal field list and documented pagination. Candidate operation `POST /rest/api/3/search/jql` is read-only search. Verify the tenant route and field IDs. Use a bounded overlap on updated time, deduplicate by issue ID and source revision, and reconcile removals separately. Obtain transition history or snapshot the observed state for historical completion metrics. Do not infer completion time from an unrelated edit.

**FAST proposal.** First prove that the same run can be fetched twice and identified consistently. Establish how retries, partial suites, skipped tests, cancelled runs, all-failed runs, reruns and timestamp corrections appear. Resolve whether results represent an attempt, a test, a suite or an aggregate. Maintain a versioned mapping from original to normalized values. If only aggregate results exist, show source suite totals with the correct grain. Disable unsupported per-test metrics and mark unsupported gates unverified.

### 6.2 Job lifecycle and recovery

1. Acquire an expiring lease per source and partition. Record a job ID, mapping version, window start and fixed upper bound. Deny overlapping refreshes for the same partition.
2. Fetch bounded pages. Validate required identifiers and types. Quarantine invalid records with a reason and redacted identifier. Keep a separate completeness flag for affected partitions.
3. Normalize timestamps to UTC, preserving source precision and the time used for ordering. Use an explicit source time zone for naive timestamps or leave ambiguous records unresolved.
4. Upsert by verified source identity. Record each attempt once. Atomically publish a completed batch and advance the checkpoint only for successful windows. Preserve the last complete data on failure. Do not advance past silently dropped records.
5. Refresh affected summaries and daily snapshots. Store calculation version, coverage period and completeness. A late correction creates an auditable revision.
6. Expose last attempted and successful sync, covered-through time, lag, row counts, duplicates, quarantines, mapping gaps and a retry action restricted to operators.

Proposed starting intervals are five minutes for FAST and fifteen for Jira, subject to owner-approved limits. Use configurable windows and bounded timeouts. Respect [Jira rate-limit guidance](https://developer.atlassian.com/cloud/jira/platform/rate-limiting/) and source retry hints. Retry transient reads with capped exponential backoff and jitter. Stop on persistent permission or schema errors. Avoid full rescans per page request. Retain the last good result with its age and a visible warning. Never interpret an outage as zero failures.

### 6.3 Identity and correlation

Maintain independent source keys and a stable internal application ID. Use an effective-dated mapping from a Jira project plus component, approved field or filter to the application. Map FAST through project, suite and optional service identifiers. Resolve ambiguous matches through a review queue. Never join by display name alone.

For release reviews, anchor each application to its exact artifact ID or a verified translation from the deployment manifest. Keep branch, commit, build, release and deployment identifiers distinct. A release can contain different builds per service. Require the target environment, suite and build match for each check. Post-deployment gates also require a matching deployment ID or approved deployment window. A timestamp alone cannot identify a build.

A Jira automation delivery item may link to several tests or suites. For the evidence gap metric, require an explicit work item to check association and an expected scope. An unrelated passing test in the same application cannot close the gap. If event-level identity is unavailable, report the correlation as unverified.

## 7. Logical data model

Propose physical DDL, migrations, indexes and realistic cardinalities during planning. The following logical entities define the required relationships. Use generated internal IDs and explicit external uniqueness constraints. Preserve stable references across renames.

| Entities | Key data and constraints |
| --- | --- |
| `application`, `repository`, `app_repository` | Stable app key, team, criticality, lifecycle, canonical repository provider ID, role and ownership. Many-to-many app/repo links. |
| `scope_version`, `scope_item`, `scope_member` | Immutable published scope, effective date, optional planned total by type, API or UI key, inclusion decision and exclusion reason. A retired area remains in historical scope. |
| `source_mapping`, `mapping_conflict` | Source instance, external selector, application, repository or suite, validity range, revision, approver and resolution. Reject conflicting active mappings unless an explicit shared mapping defines attribution. |
| `work_item`, `work_item_revision` | Unique source instance and issue ID. Preserve key, type, mapped delivery state, release, priority, owner, history and optional safe link. |
| `manual_case`, `automated_test`, `test_link` | External IDs scoped to their system, stable test key, primary test type, tags, source path, automation state and reviewed links between requirements, cases, tests, scope items and issues. Enforce unique typed pairs. |
| `suite`, `check_expectation` | Stable suite ID and versioned required checks by application, environment and gate. Distinguish a defined roster from an unknown roster. |
| `release`, `release_member`, `build`, `deployment` | Application, artifact identity, optional commit, pipeline, deployment ID, environment and deployment time. Unique release membership per application and deployable unit. |
| `run`, `attempt` | Unique source instance plus run ID, with check ID and attempt ID for case-level evidence. Record execution grain, original state, normalized outcome, sequence, time, duration, scope, environment, evidence URL and revision. |
| `gate_policy`, `gate_evaluation`, `exception` | Versioned applicability, conditions and freshness, required/advisory flag, evaluated evidence IDs, reason codes, reviewer, decision, expiry and justification. Preserve raw failures under waivers. |
| `metric_definition`, `metric_version`, `metric_snapshot`, `dashboard_layout` | Typed calculation configuration, owner, version, filters, date bucket, cohort key, numerator, denominator, exclusions, result, source watermarks and display order. |
| `strategy_item`, `template_version`, `risk` | Reviewed decisions and draft templates, risk owner, severity, scope, mitigation and links. Preserve imported fields separately from dashboard annotations. |
| `sync_job`, `checkpoint`, `quarantine`, `audit_event` | Lease owner, partition, cursor or window, job state, redacted error, actor, change summary, timestamps and correlation ID. |

Index execution lookups by application, environment, build, suite and completion time. Index active mappings, work item updates and snapshot dimensions. Document deduplication for optional source IDs before enabling a production adapter. Avoid retaining unrestricted source payloads. Confirm retention and archival policy before setting cleanup periods.

## 8. Metric catalog and configurable rules

### 8.1 Shared semantics

- Store UTC instants and use half-open time ranges `[start, end)`. Default presentation is America/Toronto, configurable. Test daylight saving transitions.
- State the observation grain on every card. Use a published scope and distinct IDs. Do not average percentages across services. Aggregate the underlying distinct populations and then divide.
- For a given application, build, environment, suite and check, use the latest eligible attempt as of the cutoff. Prefer verified source ordering. Conflicting ties are ambiguous. A newer running attempt makes the current outcome pending. Keep prior attempts for retry analysis.
- Normalize to PASSED, FAILED, SKIPPED, BLOCKED, RUNNING, CANCELLED or UNKNOWN. Preserve original status and evidence. Missing evidence is a separate condition. An unmapped value never counts as a pass.
- A zero or unknown denominator displays N/A with a reason. A known nonzero denominator and zero qualifying records yields 0% only when the observation is complete. Show counts alongside percentages. Evaluate thresholds before rounding.
- Report implementation coverage independently of execution success. A test that fails can still be implemented. Test existence alone does not demonstrate behavioral completeness.

### 8.2 Built-in metrics

| ID | Definition | Interpretation and guardrail |
| --- | --- | --- |
| M01 · Delivery | Distinct delivered, applicable Jira automation tasks / distinct in-scope Jira automation tasks. | Exclude cancelled and duplicate work by configured mapping. Show unclassified states. |
| M02 · API component automation adoption | Distinct in-scope APIs with at least one active automated test linked and reviewed / in-scope API population. | Show a provisional count against the target of 75 until scope and mappings are reconciled. Publish a percentage only for a confirmed scope. See section 8.4. |
| M03 · UI automation coverage | Same calculation as M02 for UI areas or agreed journeys. | Choose one unit per published scope. Unknown UI total stays N/A until a baseline or complete inventory is declared. |
| M04 · Execution adoption | Distinct in-scope APIs with an attributable completed execution in the selected window / same API population as M02. | A failed run establishes activity. Shared suite totals require explicit attribution. |
| M05 · Check pass rate | Latest PASSED / (latest PASSED + latest FAILED) at the declared check grain. | Display skipped, blocked, missing, running, cancelled and unknown counts separately. Never turn a partial 100% into a passing gate. |
| M06 · Completed without evidence | Count delivered, mapped, evidence-required Jira items with zero qualifying runs for the target build, environment and window after a configured grace period. | Report unlinked, incomplete and stale observations separately. A failed execution is evidence. Show failures in a separate list. |
| M07 · Stale suites | Expected active suites with last completed run older than a configured period, initially 14 days. | Separate never-run, insufficient history, inactive suites and stale feeds. |
| M08 · Environment completeness | Distinct applications with evidence in all applicable required environments for their target builds / eligible applications. | Resolve applicability per application. Track access separately. Coverage of environments does not imply success. |
| M09 · Retry instability | Checks showing both pass and fail on comparable attempts / checks with at least two comparable terminal attempts. | Compare same build, environment, check and configuration. Label as suspected instability. Requires attempt-level history. |
| M10 · Duration | Median and p95 of completed suite durations for the same suite/configuration, with sample count. | Use elapsed suite time. Do not sum parallel test durations. Omit invalid values and disclose count. |
| M11 · Open issues | Distinct active defects and risks by severity, scope and owner. | Deduplicate linked records and identify release-specific blockers explicitly. |
| M12 · Readiness | Evaluated state and counts of required checks passed, waived, blocked and unresolved for one manifest. | Use section 9. A weighted score cannot override a failed mandatory check. |

For agent-authored tests, collect reviewed provenance, human acceptance and rework only when evidence is available. Never estimate ACU consumption from test counts.

### 8.3 Custom metric editor

MVP supports distinct counts and ratios on approved datasets. Users select a grain, approved dimensions, typed predicates, time field, lookback, direction, display unit and thresholds. For ratios, apply the numerator predicate to the denominator cohort. Permit cross-source metrics only on curated, deduplicated views. No user-supplied SQL, JavaScript, query fragments or arbitrary network requests.

Example configuration for a proposed internal metric, independent of any external API schema.

```json
{
  "key": "delivered_with_evidence",
  "version": 1,
  "dataset": "delivery_evidence",
  "grain": "work_item_id",
  "calculation": "distinct_ratio",
  "denominator": {"delivered": true, "evidence_required": true, "assessable": true},
  "numerator": {"has_execution": true},
  "groupBy": ["application_id", "environment"],
  "window": "selected_build",
  "unit": "percent",
  "thresholds": {"direction": "higher_is_better", "greenAt": 98, "amberAt": 90}
}
```

For this example, green starts at 98%, amber spans 90% inclusive to 98% exclusive, and red is below 90%. These are illustrative display settings. Require explicit approval before any metric influences readiness. Validate units, scope, non-overlapping thresholds, supported filters, permissions, cardinality and denominator behavior. Show excluded counts and a sample drill-down before publishing. Keep old versions addressable. Trend comparisons across a definition change must identify the break.

<a id="coverage-model"></a>

### 8.4 Coverage calculation when FAST supplies only executions

**Start with the inventory.** FAST answers which feature-file scenarios ran. It cannot enumerate untested operations or business requirements. The dashboard owns the calculation. Keep the following measures separate on the UI, exports and API. Replace the prototype's generic “API coverage” label with the precise measure selected.

| Review question | Denominator and source | Numerator and source |
| --- | --- | --- |
| Which API components have automation? | Versioned, approved list of in-scope API components, initially the 75-API planning list. | Components with at least one active, reviewed automated scenario from the test inventory. |
| Which operations have an automated check? | Distinct in-scope operations from the approved API contract or maintained catalog for that version. | Operations targeted by at least one reviewed, implemented check. This is designed operation coverage. |
| Which mapped operations had a scenario run? | Same operation population. | Operations mapped to a scenario with a qualifying FAST result for the requested build, environment and window. Label as mapped scenario execution. |
| Which operations were actually exercised? | Same operation population. | Distinct operations with verified request evidence for that run, optionally paired to a specific response assertion. Keep N/A without that evidence. |
| Which required scenarios have automation? | Reviewed, deduplicated business cases marked automation-eligible from case exports or an approved test matrix. | Distinct eligible cases mapped to active automated scenarios, regardless of their last result. |
| Which implemented scenarios ran? | Active scenarios selected for that suite and build from a test manifest. | Distinct selected scenarios matched to eligible FAST executions. Report missing, skipped and failed separately. |
| What passed? | Executed checks with terminal pass or fail, under M05. | Latest passing checks. This percentage is an outcome metric. |

**MVP input workflow.** Let an automation lead load controlled CSVs or maintain the equivalent mappings in the application. A first pilot can cover a single service with its reviewed operation list. Show its denominator as service-only. Do not extrapolate that percentage to all 75 APIs. Keep source versions, effective dates and reviewer evidence.

1. Import the in-scope component roster, including services with no test results. Confirm whether the initial 75 entries are components, independently deployed APIs or individual operations. Classify them before computing M02. Distinguish assigned targets from actual counts.
2. For operation coverage, import an approved operation CSV or extract operations from each service's versioned [OpenAPI description](https://spec.openapis.org/oas/v3.1.1.html). Identify each operation by component, API version, HTTP method and normalized route template. Carry the source spec revision and optional operation ID. Resolve aliases and deprecations explicitly. Exclude health or admin routes only by an approved scope decision. If no complete contract exists, use a reviewed endpoint list or show inventory incomplete.
3. Inventory executable scenarios independently of FAST. Initially import a reviewed scenario list and case links. Later generate a versioned manifest from `.feature` files at build time using a [Gherkin parser](https://github.com/cucumber/gherkin). Preserve feature path, source revision, tags, logical scenario ID and automation status. Exclude draft, disabled, retired and undefined checks from implemented counts. A feature file alone cannot prove its steps are implemented.
4. Map each test to one or more operation IDs, UI journeys or case IDs using reviewed tags or a mapping file. A feature may cover many endpoints. Count only intentional test targets. Omit authentication, setup and cleanup calls unless the scenario asserts them as the behavior under test.
5. Join FAST project, suite and the verified external scenario identifier to the manifest. Confirm which identity fields survive reporting. Prefer a stable existing ID or tag. If FAST omits it, use a reviewed versioned crosswalk with scope and full feature identity. Never assume that a title is unique. Quarantine collisions and show the unmatched count. If no reliable link exists, retain aggregate execution analytics and suppress the joined metric.
6. Start every coverage query from the approved population and left join the mappings, then the filtered FAST runs. Keep conditions for build, environment and time on the execution side of the join. A filter on only matched executions would erase untested targets. Deduplicate at the chosen target grain before counting. Save metric version, scope, mapping revision and build identity with the result.

**Minimum pilot.** Start with one API component, one contract version and one feature suite. If the three sources agree, automate inventory refresh in CI by exporting the operation inventory and scenario manifest at the tested revision. Keep a reviewed mapping override for exceptions. This avoids a permanent manual spreadsheet for each repository.

**Minimal synthetic import example.** Each code block is a separate CSV. The import job supplies source revision, reviewer and effective date. Column names describe the proposed catalog. They make no assumptions about the FAST response.

```csv
component_id,application_id,owner,in_scope
CUSTOMER-API,DEMO,Team-A,true
```

```csv
target_id,component_id,api_version,method,path_template,in_scope
OP-1,CUSTOMER-API,v1,GET,/customers/{id},true
OP-2,CUSTOMER-API,v1,POST,/customers,true
OP-3,CUSTOMER-API,v1,DELETE,/customers/{id},true
```

```csv
scenario_id,component_id,feature_path,automation_state
SC-01,CUSTOMER-API,customers/read.feature,ACTIVE
SC-02,CUSTOMER-API,customers/create.feature,ACTIVE
```

```csv
scenario_id,target_id,link_type,review_state
SC-01,OP-1,ASSERTS,APPROVED
SC-02,OP-2,ASSERTS,APPROVED
```

```csv
source_project,source_suite,source_scenario_key,scenario_id
demo,regression,example-read,SC-01
demo,regression,example-create,SC-02
```

**Expected result.** For this pilot, FAST shows only SC-01 passing on B42 SIT. Component adoption is 1/1. Designed operation coverage is 2/3. Operations with mapped execution are 1/3. Scenario execution is 1/2 when both were expected. Pass rate is 1/1. Verified HTTP operation coverage is N/A without runtime evidence. A new approved operation with no tests changes the operation fractions to 2/4 and 1/4, even if FAST reports no new runs.

A failed scenario may have stopped before sending any request. If actual HTTP coverage becomes a goal, collect a separate, approved summary at the Rest Assured client or test gateway. Record run ID, scenario ID, component, method, route template, outcome and whether an assertion was observed. Exclude payloads, tokens, raw URLs, query strings and customer identifiers. This optional enhancement must not block the MVP.

**Edge cases.** A [Scenario Outline](https://cucumber.io/docs/gherkin/reference/) can produce multiple executions. Count the logical scenario once for design and retain example rows and retries for run-level analysis. If all examples are mandatory, require all expected rows for completion. Prevent counted duplicates across repository mirrors, retries, overlapping target mappings or aliases. When a mapping inventory is partial, expose confirmed counts, incomplete scope and reasons. A target is uncovered only when the relevant inventory and mapping review are complete. Display “unknown” separately from “no automation”.

**Persistence additions.** Model `operation`, `scenario_manifest`, `scenario_identity`, `scenario_target` and optional `request_evidence`. Use revisioned foreign keys and reviewed typed links. Keep FAST execution identity separate from the durable scenario ID. Store declaration and observation timestamps independently. Preserve a history of mappings on feature rename or contract change.

## 9. Release evidence and Eirene readiness

Treat these as proposed review rules until confirmed by the release owner. Allow versioned policies by application and environment. Only approved required gates affect the decision. A missing policy or empty required set produces UNCONFIGURED.

| Stage | Proposed trigger and checks | Execution and evidence |
| --- | --- | --- |
| Local / CI | Pull request or candidate build. Start changed services with deterministic fixtures and stubbed dependencies. Run focused Rest Assured and contract checks. | Local or CI runner. Associate evidence through a verified candidate commit/build relationship. |
| Dev | Post-deployment health, critical API smoke and applicable compatibility checks. | Dev runner. Devin can use dev OpenShift/ECS within granted capabilities. Confirm app connectivity and permissions. |
| SIT | Post-deployment cross-service journeys, broader API regression, contract verification and Playwright sanity. | Authorized SIT runner. Devin access remains unconfirmed. |
| UAT | Post-deployment business-critical smoke, exception review and sign-off evidence. | Approved UAT pipeline or authorized reviewer. Devin has no UAT access. Preserve environment boundaries even if FAST exposes UAT reports. |

For every required gate, evaluate the policy revision, eligible deployment, required suite roster, evidence age, completeness and latest outcomes. Keep the supporting IDs. Reject wrong-build or wrong-environment evidence. Unconfirmed access does not imply failure. An unavailable source cannot create a pass.

Apply this order for a selected release.

1. If required policy, application membership or build identity is undefined, return UNCONFIGURED and list known blockers separately.
2. A known unresolved release blocker or an unwaived failure or blocked outcome on a required check yields BLOCKED. Missing data elsewhere cannot hide a known blocker.
3. Unmapped, stale, missing, skipped, cancelled, running or ambiguous required evidence yields REVIEW NEEDED. Distinguish each reason. If feeds are incomplete, preserve the last known result with its timestamp.
4. Count only valid, scoped, authorized exceptions with justification and expiry. Preserve the underlying outcome. If all remaining checks pass, show READY WITH EXCEPTIONS. Never apply a waiver to a different build or waive a non-waivable policy.
5. All required evidence complete, fresh and passing with no blockers yields READY FOR REVIEW. A separate recorded approval is needed for formal sign-off. Re-evaluate on rerun, policy change or waiver expiry. Never promote a build from this dashboard.

### Worked acceptance example

Use the following synthetic case for the first demonstration. All identifiers and timings are illustrative. Assume a complete, fresh feed after the grace period. All checks below are required and the release manifest maps the application to build B42. The approved API population is three. The scope contains two UI journeys.

| Check | Scope item | Jira work | Automated | Target build and environment | Evidence |
| --- | --- | --- | --- | --- | --- |
| C1 | API A | T1 Done | Yes | B42 SIT | Attempt 1 failed, attempt 2 passed. Attempt 2 is delivered twice. |
| C2 | API B | T2 Done | Yes | B42 SIT | Failed. |
| C3 | API C | T3 In progress | No | B42 SIT | Missing. |
| C4 | UI J1 | T4 Done | Yes | B42 SIT | Passed only on B41. |
| C5 | UI J2 | T5 In progress | No | B42 SIT | Missing. |

Expected output for B42 SIT with explicit links from each task to its check and no other blockers.

- Delivery is 3/5. API coverage is 2/3. UI coverage is 1/2. API execution adoption is 2/3.
- Latest results show one pass, one failure and three missing checks. Pass rate is 1/2. The repeated C1 record changes no total.
- T4 alone is completed without current evidence. T2 has failing evidence. The custom metric above is 2/3. Readiness is BLOCKED.
- If C2 subsequently passes, pass rate becomes 2/2 but readiness remains REVIEW NEEDED. B41 never satisfies B42. Only a complete passing roster can yield READY FOR REVIEW.
- Repeat with the FAST partition unavailable. Do not report T4 as a confirmed gap based on an incomplete feed. Retain the last known results with a freshness warning.

## 10. Proposed dashboard API

Use a versioned, same-origin HTTPS API. These are **new dashboard routes**. They are independent of the Jira and FAST upstream routes. Commit the OpenAPI contract and example payloads before parallel UI and backend work. Maintain compatibility within the major version.

| Route under `/api/v1` | Purpose |
| --- | --- |
| `GET /overview`, `GET /trends` | Scoped cards, status distribution, historical points and data freshness. |
| `GET /applications`, `GET /repositories`, `GET /scope-items` | Discover accessible units, active scope, owners, versions and mapping health. |
| `GET /tests`, `GET /executions`, `GET /executions/{id}` | Catalog, execution summaries, individual attempts and permitted links. |
| `GET /coverage`, `GET /coverage/targets` | Select component adoption, designed operations, mapped executions, verified HTTP, case automation or UI journeys. List each target with its linked checks, last evidence, state and gap reason. |
| `GET /traceability`, `GET /work-items`, `GET /issues` | Filter incomplete chains, delivery states, defects and risks. |
| `GET /readiness`, `GET /gates/{id}/evidence` | Evaluate an explicit build or release manifest and return the decision trace. Never silently substitute the most recent passing release. |
| `GET /metrics`, `POST /metrics/preview`, `POST /metrics`, `POST /metrics/{id}/versions` | Discover approved measures, evaluate drafts with bounded cost, publish or revise typed definitions. |
| `GET /layouts/me`, `PUT /layouts/me` | Persist personal card ordering, grouping, chart type and filter defaults. |
| `POST /imports/preview`, `POST /imports/{id}/apply` | Validate imports and present additions, updates, exclusions, reference errors and collisions. Apply the same validated content and catalog version atomically. |
| `GET /mappings`, `POST /mappings`, `PATCH /mappings/{id}` | Maintain effective-dated source relationships with validation, preview and audit. |
| `GET /sync/jobs`, `POST /sync/jobs` | View health and enqueue an authorized bounded refresh. Return job ID and 202. |
| `POST /gates/{id}/exceptions`, `POST /reviews` | Record scoped human decisions, expiry and supporting references only when policy permits. |
| `POST /exports`, `GET /exports/{id}` | Generate a scoped CSV, check authorization again on download and expire it under approved policy. |

Prefer stable IDs, ISO 8601 timestamps with offsets, UTC serialization, cursor pagination with stable tie-breaks, allowlisted sort keys and consistent errors with a safe message, code, field errors and correlation ID. Use optimistic concurrency for configuration and idempotent submissions for jobs and imports. Reject invalid combinations of environment and build. Return a clear reason when a field is unavailable. All links must use approved destinations.

Example for the three-operation pilot.

```http
GET /api/v1/coverage?applicationId=DEMO&measure=mapped_operation_execution&buildId=B42&environment=SIT
```

```json
{
  "measure": "mapped_operation_execution",
  "scopeVersion": "demo-1",
  "mappingVersion": "map-1",
  "applicationId": "DEMO",
  "buildId": "B42",
  "environment": "SIT",
  "numerator": 1,
  "denominator": 3,
  "percent": 33.33,
  "unknownTargets": 0,
  "completeness": "COMPLETE",
  "evidenceType": "MAPPED_SCENARIO",
  "asOf": "2026-12-19T15:00:00Z",
  "drilldown": "/api/v1/coverage/targets?applicationId=DEMO&measure=mapped_operation_execution&scopeVersion=demo-1&mappingVersion=map-1&buildId=B42&environment=SIT"
}
```

For unavailable metrics, return null values with machine-readable reasons such as `SCOPE_UNCONFIRMED`, `AMBIGUOUS_IDENTITY`, `RUNTIME_EVIDENCE_UNAVAILABLE` or `STALE_SOURCE`. Return known partial counts separately. Include a consistent snapshot token in production drill-down and export responses so navigation reproduces the card.

## 11. Engineering and operational requirements

### Access, privacy and audit

- Use approved enterprise SSO and group mappings. Decide with the identity team how inherited Jira restrictions and FAST entitlements are preserved. Do not expose unauthorized aggregates through search, totals, caches, links or exports. Restrict unresolved access scopes until reviewed. Apply [server-side authorization checks](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) on every request.
- Use approved runtime secret injection and separately scoped service identities. Never commit tokens, personal OAuth credentials, customer data, production responses or internal connection details to examples. Keep all upstream credentials out of the frontend.
- Validate imported data and link destinations. Treat issue text as untrusted content. Escape spreadsheet formula prefixes on CSV export. Audit imports, source changes, mapping decisions, threshold publication, manual runs, exports and review decisions.
- Keep the public reference repository separate from internal development. Store actual field maps, approved fixtures, network details and deployment values only in authorized locations. Unverified connectivity is a blocker for live validation, not for fixture development.

### Performance and resilience

Proposed pilot targets, subject to measured capacity and owner approval, are p95 under two seconds for cached summary requests and under three seconds for paged drill-downs. Benchmark with a synthetic portfolio of at least 200 repositories, 75 components and one million attempts, a documented concurrency level and a repeatable workload. Report warm and cold timings, query plans, cache policy and test dataset sizes. Bound exports and backfills separately.

Expose health, readiness, job lag, last success, source failures, rate-limit deferrals, unmatched identities, duplicated events and metric computation duration. Separate process health from upstream availability. A source outage should preserve the ability to review permitted historical data. Define recovery steps for expired credentials, mapping conflicts, corrupt pages, schema drift and failed migrations.

### Build, deploy and recover

Plan local startup with the approved Java and Node versions, a disposable PostgreSQL instance, deterministic mocks and one documented command per build, test and reset action. Prefer supported internal alternatives if containers cannot run in the development environment. An empty local database must be reproducible from tracked migrations and synthetic seed data.

Propose Lightspeed stages for compile, unit and contract tests, dependency checks, image creation, migration compatibility, dev deployment, smoke tests, SIT integration review and approved UAT verification. Separate this platform's own deployment checks from evidence displayed about OMC services. Confirm cluster namespaces, service identities, egress, runtime config, resource quotas, probes, monitoring and secret ownership before deployment. Use backward-compatible migrations and rehearse application rollback against the prior supported schema. Provide a runbook with job pause, replay, rollback and restore verification.

## 12. Managed Devin execution plan

The parent owns the architecture, integrated backlog and contracts. Keep the parent focused on one milestone at a time. Start implementation only after plan approval. Use a maximum of two concurrent children as a planning preference. Run sequentially when tasks share files, design decisions or database migrations. No child may create additional sessions. Where managed sessions are unavailable, execute the same work packages as ordinary sessions with explicit handoffs.

### PR sequence

These are suggested PR boundaries. Split a row further when a single focused session cannot validate its deliverable.

| ID · owner | Depends on | Deliverable and exclusive file scope | Exit evidence |
| --- | --- | --- | --- |
| P0 · parent | Planning approval | Record architecture, owner decisions, invariants, metric definitions and sanitized example contracts in `docs/` and `contracts/`. | Confirm source capability matrix, screen access and example arithmetic. |
| P1 · foundation | P0 | Set up Spring Boot and React shells, build checks, PostgreSQL migrations, identity boundary and local fixture profile. Single owner of root build files. | Clean checkout builds and runs. Production profile rejects seed data. |
| P2 · coverage pilot | P1 | Catalog, typed links, reviewed CSV import and service-level coverage in backend catalog and reconciliation packages. | Reproduce section 8.4, including a target with no FAST activity. |
| P3 · UI pilot | P1 | In `frontend/`, build navigation, overview, coverage drill-down and evidence drawer using P0 fixtures. | Confirm keyboard access, mock states and screenshot comparison. May overlap P2. |
| P4 · FAST | P2 | Implement FAST adapter and fixture contract tests inside its package. Use approved documentation for any live binding. | Replay and corrections are idempotent. Validate scenario identity with a sanitized example or flag the adapter as fixture-only. |
| P5 · Jira | P2 | Implement Jira adapter and fixture contract tests inside its package. | Demonstrate pagination, mapped delivery states, restricted data and retries. May overlap P4 with stable shared contracts. |
| P6 · parent integration | P2–P5 | Integrate the pilot across database, both adapters and UI. Include a minimal build match and evidence check for the worked example. Own shared migrations, endpoint wiring and lockfiles. | Demonstrate matching build, older build, missing case and failed result. Review before expanding. |
| P7 · analytics | P6 | Metric definitions, versioned publication, daily snapshots, custom preview, filters and evidence lists. | Reconcile numerator, denominator and drill-down. Test stale and zero-data behavior. |
| P8 · readiness | P7 | Readiness policy, releases and gates, exception history and evaluator tests. | Pass section 9, including failed SIT and unavailable UAT. |
| P9 · MVP UI | P8 | Integrate inventory, backlog, issues, mapping, source health, metrics editor, readiness views and exports. Split by screen family. | Verify dates, links, accessible filtering and source-owned fields. |
| P10 · delivery | P9 | Approved deployment templates and runbook in `deploy/` and operational docs. | Validate configuration and dev rollout and rollback where authorized. |
| P11 · independent verification | P9 | End-to-end, visual, authorization, resilience and load checks in dedicated test paths. | Attach evidence and unresolved defects. May overlap P10 with no shared writes. |
| P12 · parent review | P10, P11 | Consolidate findings, reconcile live pilot data, document limitations and handoff. | Obtain human release decision. List deferred M2 and M3 items separately. |

### Child assignment template

```text
Work package [ID] on [approved repo and branch, base commit].
Read the spec sections [numbers], shared contract [version], assigned screenshots and previous handoff.
Deliver [one outcome] within [owned paths]. Out of scope [other modules].
Use approved fixtures for unavailable dependencies. Do not invent upstream fields.
Run [checks] and demonstrate [acceptance examples].
Return one PR, evidence, limitations and a handoff. No nested sessions, merges or deployments.
If a shared contract must change, propose the change to the parent before continuing.
```

**Coordination.** Give each child an approved base commit, its own branch, a short time or usage budget agreed by the owner, and only the source access it needs. The parent reviews the diff and test evidence, resolves contracts centrally and runs combined tests on the integrated branch. Rebase dependent work on accepted changes. Avoid overlapping edits to lockfiles, migration numbering, schemas and generated clients. Stop repeated retries when a dependency is unavailable. Track actual effort where telemetry exists. Do not assume that parallel work reduces total ACUs.

**Handoff.** Record session ID, purpose, base and final commit, PR, changed paths, decisions, tests and actual results, mock versus live validation, outstanding risks and next eligible work in the approved target repository. A fresh parent must be able to reconstruct state without access to chat history.

## 13. Verification and release acceptance

| ID | Test and acceptance condition |
| --- | --- |
| A01 · Scope | Import an approved scope containing an untested component. The denominator includes it. Removing one target requires a reviewed new scope version and preserves history. |
| A02 · Operation inventory | Run the three-operation example in section 8.4. Prove that a perfect FAST pass rate leaves two operations without mapped execution. An additional unseen operation changes the denominator. |
| A03 · Scenario identity | Repeat a result, rename a feature, reuse a title in another repo and expand a Scenario Outline. No false join or duplicate target is created. Ambiguous rows are reviewable. |
| A04 · Source ingestion | Simulate pagination, an overlapping window, a crash mid-batch, a rate limit, an invalid record, a corrected outcome and expired access. Resume without losing or duplicating facts. |
| A05 · Jira evidence | Use section 9. Distinguish completed with a failure, completed without a matching run, still in progress, unmapped and unassessable. |
| A06 · Build isolation | Show B41 passing and B42 failing. B42 stays blocked. A later passing rerun cannot cover missing required checks. |
| A07 · Access | Attempt cross-application access through detail, summary, search and export. No hidden facts appear. Confirm Devin has no UAT execution option. |
| A08 · Metric editor | Publish a typed ratio. Test exact boundaries, zero denominator, missing attributes, version rollback, unauthorized edits and consistency with exported rows. |
| A09 · Gates | Evaluate unconfigured policy, expired waivers, advisory failures, stale evidence, missing deployment association and non-waivable blockers. Preserve original outcomes. |
| A10 · UI | Review implemented pages against section 5 on desktop and mobile. Verify focus, filters, deep links, chart alternatives, empty states and controlled errors. |
| A11 · Operations | Verify a single scheduler lease across two replicas, target latency measurements, migration compatibility, source outage handling and rollback instructions. |
| A12 · Pilot reconciliation | For one authorized application, reconcile a complete chosen run and one missing case manually with FAST, Jira and the reviewed inventory. Explain every discrepancy. Do not claim live acceptance based on fixtures. |

**Evidence for each PR.** Provide a concise change summary, checks executed, results and links to permitted artifacts. Include screenshot comparisons for UI changes and before/after calculations for metric changes. Report every skipped check and its reason. A successful build alone does not constitute acceptance.

**MVP readiness review.** Require the applicable acceptance cases to pass, source owners to confirm mapping semantics, a named operational owner and a reviewed list of limitations. If only synthetic data is available, label the milestone “demonstration complete, live validation pending”. Keep formal approval separate from computed dashboard state.

## 14. Decisions to resolve

| Priority | Decision and proposed owner | Safe default while pending |
| --- | --- | --- |
| Before coverage sign-off | Automation lead and API owners confirm the unit behind 75, supply a versioned roster, identify available OpenAPI files and agree eligible manual cases and UI journeys. | Pilot a reviewed endpoint CSV. Label incomplete populations and withhold unsupported percentages. |
| Before live FAST integration | FAST owner provides sanitized scenario payloads with retry, outline and failure examples, identity fields, build/environment semantics, pagination and permitted access. | Use the synthetic manifest and adapter. Suppress unmappable joins. |
| Before live Jira integration | Jira owner confirms project filters, custom fields, applicable resolutions, source visibility and item-to-test links. | Use fixture work items. Do not infer component ownership from text. |
| Before readiness sign-off | Release lead confirms Eirene criteria, mandatory suites, acceptable freshness, deployment linkage, waiver authority, sign-off record and runner ownership. | Treat all proposed policies as unconfigured until approved. |
| Before hosting | Platform team confirms repository structure, approved versions, identity integration, database, deployment pipeline, storage, access and retention. | Keep the pilot local with synthetic data. No infrastructure changes. |
| Later integration | Test management owner confirms migration timeline, ID crosswalk and any mandatory reporting during transition. | Preserve system-qualified case IDs and evidence links. |

**First action for Devin.** Return the planning deliverables in section 1. Prioritize one real question for the owner — which stable identifier can connect a FAST execution to a reviewed feature scenario? The component roster and scenario mapping pilot can proceed with synthetic identifiers after approval.
