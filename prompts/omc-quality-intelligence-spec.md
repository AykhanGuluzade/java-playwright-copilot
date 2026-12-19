# OMC Quality Intelligence Platform

**Implementation specification for Devin · v1.0 · 19 December 2026**  
**Initial mode** — Plan only. **First milestone** — Prove that the dashboard can reconcile Jira delivery status with FAST execution evidence for one application and one build.

**Coverage decision.** Devin maintains the endpoint inventory and test mappings in each component’s Jira automation task. The read-only dashboard calculates implementation coverage from reviewed Jira records and retrieves execution evidence from FAST. These are the only two external MVP data sources. See [section 8.4](#coverage-model) for the publishing workflow, schema, examples and acceptance calculations.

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
5. **Validation.** Walk through the worked examples in sections 8.4 and 9. Identify which outputs can be shown before live access is available.
6. **Stop for approval.** Present the proposed first implementation task. Wait for explicit approval before implementing the agreed plan.

### Short Plan Mode command

Copy this block if the package has been extracted at the target repository root. Adjust the path if the file was placed elsewhere.

```text
Read docs/omc-quality-intelligence-spec.md and inspect its 10 UI images. Plan the Jira + FAST MVP. Use Devin-maintained Jira inventories for coverage and FAST for execution. Validate both worked examples. Propose at most two concurrent children. Wait for approval before coding or launching sessions.
```

## 2. Product decisions and boundaries

The dashboard should let an automation lead answer three questions in one review. What did teams say they completed? Which tests actually ran for the target build? Where is the evidence missing, stale or failing?

| Known context | Design consequence |
| --- | --- |
| OMC has more than 200 repositories, many microservices and external tools. The initial scope contains 75 APIs. | Track applications, repositories, APIs, UI areas and external dependencies independently. The initial estimate is editable. A repository count cannot serve as the API denominator. |
| Rest Assured tests live in the owning API repositories. Playwright tests live in a separate automation repository. | Preserve these locations. Store links and stable identifiers in the dashboard. A single UI suite may cover several applications. |
| Devin identifies endpoints in each API repository and documents them in its component Jira automation task. Jira also tracks implementation work. FAST receives the feature scenario executions. | Use the Jira inventory as the endpoint denominator. Derive confirmed implementation from reviewed, merged checks. Use FAST only for execution evidence. |
| Zephyr Enterprise is a separate platform. A transition to Octane is planned for 2027. | Keep external manual case references independent of the tool. Allow later remapping. Defer native test management connectors until the migration contract is available. |
| Devin has dev OpenShift/ECS access and no UAT access. SIT access is unconfirmed. | Keep execution authority separate from evidence visibility. Verify dev application reachability independently. Do not assign Devin a UAT execution task. |
| The team wants customizable metrics, management visibility and Eirene readiness reviews. | Make formulas, scope, freshness, missing evidence, thresholds and drill-down records visible. Eirene criteria require owner confirmation. |

**Proposed baseline.** One monorepo with a modular Spring Boot backend, React and TypeScript frontend, PostgreSQL, Lightspeed CI/CD and OpenShift deployment. Prefer the approved internal starter and build tooling. Confirm whether the delivery platform allows two deployables in one repository. If separate repositories are required, publish the same versioned API contract to both builds.

**Out of scope for the MVP.** Dashboard-initiated test execution, auto-remediation, dashboard writes to Jira, credentials for end-user environments, source repository scans, deployment enforcement and replacement of Jira, FAST or test management. Release authority remains with the existing delivery process. Treat the prototype as a visual reference. Its manual data entry and example numbers do not establish production behavior.

### Milestones

| Milestone | Outcome and exit condition |
| --- | --- |
| M0 · Evidence pilot | One component task with reviewed endpoint coverage and synthetic FAST attempts travels through ingestion, persistence, API, overview and drill-down. Replaying either source changes no totals. |
| M1 · Operational MVP | Pilot with permitted source data. Deliver versioned Jira inventories and scenario links, source health, overview, inventory, coverage, backlog, issues, build-specific readiness, a constrained custom metric editor, filters and exports. Complete the launch tests in section 13. A fixture-only demo must remain visibly labelled. |
| M2 · Planning and scale | Add full traceability editing, reusable templates, strategy decisions, extended bulk imports, snapshot comparison, additional metric families and controlled onboarding across teams. |
| M3 · Optional integrations | Assess optional GitHub change detection, Lightspeed deployment events, Octane, and approved AI productivity data independently. Reuse the same IDs and interface boundaries. |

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

**New service.** Register the application and its owner, associate repositories and scope items, identify the canonical Jira automation task for each component, then map Jira selectors and FAST projects/suites. Preview candidate matches and conflicts. Publish an effective-dated mapping after review. Show historical remapping effects before a backfill.

**Metric creation.** Select an approved dataset, grouping, scope, time window and calculation. Preview the result with numerator, denominator, excluded records and missing data. Publish a version and place it on a dashboard. Changes must be reviewable and reversible.

## 4. Architecture and ownership

```mermaid
flowchart TD
    V[Devin repository discovery and test generation] --> J[Jira task and coverage snapshot]
    J --> A[Jira adapter]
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
| `contracts/` | Versioned dashboard API contract, normalized schemas, sanitized fixtures and compatibility tests. |
| `deploy/` | Approved container, Helm or equivalent deployment definitions and environment overlays. No secrets. |
| `docs/` | Architecture decisions, screen references, metric catalog, source mappings, operational runbook and milestone handoffs. |

Backend modules should cover catalog, Jira, FAST, reconciliation, ingestion, execution, metrics, readiness, access and audit. Keep common identifiers and time handling small. Prevent direct dependencies between third-party DTOs and UI responses. Prefer a single database with explicit service ownership of writes.

## 5. Screen references and interaction requirements

The [original prompt and screenshot gallery](https://github.com/AykhanGuluzade/java-playwright-copilot/blob/4f30c6245875494befdd4291c4a42a1271270173/prompts/omc-quality-intelligence-plan-mode.md) provides a fallback when only the Markdown file is available. Prefer the packaged JPEGs below. Paths are relative to this document.

| Screen | Required behavior |
| --- | --- |
| [Overview](./assets/omc-quality-intelligence/automation-overview.jpg) | Show registered repositories, full and partial endpoint coverage, inventory completeness, UI coverage, unresolved issues, trend, inventory distribution and gates. Add data freshness and a visible scope selector. Each number opens the underlying records. |
| [Strategy](./assets/omc-quality-intelligence/strategy.jpg) | Group objectives by API, UI, contract, local loop, agentic testing and readiness. Track owner, decision, notes and Jira references. |
| [Execution backlog](./assets/omc-quality-intelligence/execution-backlog.jpg) | Show Jira delivery states, assignee, priority, due date and links. Add evidence status and filters for blocked or completed-without-evidence items. |
| [Test inventory](./assets/omc-quality-intelligence/test-inventory.jpg) | Show stable test ID, type, area, source repo, owner, implementation status and latest result. Expand to attempts, duration, build, environment, manual references and report link. |
| [Coverage](./assets/omc-quality-intelligence/coverage.jpg) | Add a component → method and route → required checks → scenario → FAST attempts drill-down. Display fully automated, partial, pending and unknown counts. Show Jira source task, analyzed commit, latest review, gaps by category, generation state, merge evidence, build and execution outcome. Keep UI journeys separate. |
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
| Jira Cloud | Configured projects and filters, stable issue IDs, keys, issue type, status/category, assignee or team ID, components, release links, priority, dates and selected custom fields, coverage pointers, attachment metadata and reviewed per-component snapshots. | A Done issue does not prove automation exists or passed. A Done category may include cancelled work. Define delivered and excluded resolutions per project. |
| FAST | Discover whether projects, suites, test IDs, run and attempt IDs, build, environment, commit, dates, outcomes, durations, report links and change timestamps are exposed. | A REST API alone does not guarantee test-level data, historical lookup, build identity or incremental sync. Do not invent a URL, path, field, authentication scheme or rate limit. |
| Managed catalog | Owner, scope, lifecycle, effective mappings, suite expectations, readiness policy and evidence exceptions. | Unmapped records cannot automatically inherit another application's owner or gate result. |
| Future sources | GitHub for optional change detection, Lightspeed for deployment identity and timestamps, Octane for case and execution links. | Do not count the same run twice when multiple systems display it. Assign a primary source per fact. |

**Jira proposal.** Use the supported [Jira Cloud issue search API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/) with scoped JQL, a minimal field list and documented pagination. Candidate operation `POST /rest/api/3/search/jql` is read-only search. Verify the tenant route and field IDs. Use a bounded overlap on updated time, deduplicate by issue ID and source revision, and reconcile removals separately. Obtain transition history or snapshot the observed state for historical completion metrics. Do not infer completion time from an unrelated edit.

For each changed inventory task, fetch its designated snapshot using the [Jira Cloud attachment API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-attachments/) with the approved read identity. Respect issue and attachment visibility. Publish a new internal revision only after validation. Handle restricted documents as inaccessible. Never count them as tasks with zero endpoints. Follow section 8.4 for the field fallback.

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

A Jira automation delivery item may link to several tests or suites. For the evidence gap metric, require an explicit work item to check association and an expected scope. An unrelated passing test in the same application cannot close the gap. If event-level identity is unavailable, report the correlation as unverified. A single passing run can satisfy the narrow “some evidence exists” condition for M06. The issue drill-down must still identify every missing expected scenario. Never use M06 as proof of complete coverage.

## 7. Logical data model

Propose physical DDL, migrations, indexes and realistic cardinalities during planning. The following logical entities define the required relationships. Use generated internal IDs and explicit external uniqueness constraints. Preserve stable references across renames.

| Entities | Key data and constraints |
| --- | --- |
| `application`, `repository`, `app_repository` | Stable app key, team, criticality, lifecycle, canonical repository provider ID, role and ownership. Many-to-many app/repo links. |
| `scope_version`, `scope_item`, `scope_member` | Immutable published scope, effective date, optional planned total by type, API or UI key, inclusion decision and exclusion reason. A retired area remains in historical scope. |
| `source_mapping`, `mapping_conflict` | Source instance, external selector, application, repository or suite, validity range, revision, approver and resolution. Reject conflicting active mappings unless an explicit shared mapping defines attribution. |
| `work_item`, `work_item_revision` | Unique source instance and issue ID. Preserve key, type, mapped delivery state, release, priority, owner, history and optional safe link. |
| `coverage_snapshot`, `inventory_review` | Unique source instance, issue ID, component and revision. Store schema version, attachment ID or field revision, checksum, commit, effective dates, scope review, validation state and superseded revision. Maintain one approved current revision per scope. |
| `endpoint`, `required_check`, `exemption` | Key each route by component, API version, HTTP method and route template. Version required behaviors and explicit exclusions. Preserve natural keys across snapshots. |
| `scenario_revision`, `check_scenario`, `fast_identity` | Component-scoped stable scenario ID, feature path, lifecycle state, review and merge references, reviewed check links and effective-dated FAST project, suite and source identity. Enforce unique active identity within scope. |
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
| M02 · API component automation adoption | Distinct in-scope API components with at least one confirmed merged check / in-scope API population. | Show a provisional count against the target of 75 until scope and mappings are reconciled. Publish a percentage only for a confirmed scope. See section 8.4. |
| M03 · UI automation coverage | Distinct UI areas or journeys with a reviewed, merged automated check / all approved units of the same type. | Choose one unit per published scope. Unknown UI total stays N/A until a baseline or complete inventory is declared. |
| M04 · Execution adoption | Distinct in-scope APIs with an attributable completed execution in the selected window / same API population as M02. | A failed run establishes activity. Shared suite totals require explicit attribution. |
| M05 · Check pass rate | Latest PASSED / (latest PASSED + latest FAILED) at the declared check grain. | Display skipped, blocked, missing, running, cancelled and unknown counts separately. Never turn a partial 100% into a passing gate. |
| M06 · Completed without evidence | Count delivered, mapped, evidence-required Jira items with zero qualifying runs for the target build, environment and window after a configured grace period. | Report unlinked, incomplete and stale observations separately. A failed execution is evidence. Show failures in a separate list. |
| M07 · Stale suites | Expected active suites with last completed run older than a configured period, initially 14 days. | Separate never-run, insufficient history, inactive suites and stale feeds. |
| M08 · Environment completeness | Distinct applications with evidence in all applicable required environments for their target builds / eligible applications. | Resolve applicability per application. Track access separately. Coverage of environments does not imply success. |
| M09 · Retry instability | Checks showing both pass and fail on comparable attempts / checks with at least two comparable terminal attempts. | Compare same build, environment, check and configuration. Label as suspected instability. Requires attempt-level history. |
| M10 · Duration | Median and p95 of completed suite durations for the same suite/configuration, with sample count. | Use elapsed suite time. Do not sum parallel test durations. Omit invalid values and disclose count. |
| M11 · Open issues | Distinct active defects and risks by severity, scope and owner. | Deduplicate linked records and identify release-specific blockers explicitly. |
| M12 · Readiness | Evaluated state and counts of required checks passed, waived, blocked and unresolved for one manifest. | Use section 9. A weighted score cannot override a failed mandatory check. |

M13–M19 in section 8.4 are also built-in MVP measures. Keep endpoint scope, implementation and execution evidence independent.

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

### 8.4 Endpoint coverage from Devin-maintained Jira tasks

**Decision.** Use one existing API automation task per component. Devin discovers endpoints in the component repository, documents them in Jira and updates the same task when it generates tests. Jira is the coverage inventory. FAST supplies scenario runs and outcomes. The dashboard reads both sources. It needs neither Swagger nor direct application repository access for MVP coverage.

#### Responsibilities and update sequence

| Step | Actor | Required evidence |
| --- | --- | --- |
| 1. Establish scope | Automation lead | Approved component roster with canonical Jira task per component, repository key, expected deployment unit and owner. Include components with no tasks or tests as visible onboarding gaps. |
| 2. Discover | Repository Devin session | Record repository and analyzed commit. Enumerate effective HTTP methods and public route templates, including class prefixes, inherited controllers, route aliases, conditional and programmatically registered handlers. Include zero-test endpoints. Record approved exclusions and unresolved routes. |
| 3. Verify the inventory | Independent reviewer or separate validation session followed by owner review | Cross-check the inventory against source or a deterministic route listing for that revision. Reconcile additions, changes and deletions. Approve a versioned list of required behaviors and any exemptions. Confirm the baseline even when the number of tests is zero. |
| 4. Generate and link | Repository Devin session | Add stable test IDs, feature paths and explicit links to the checks actually asserted. Record new scenarios as GENERATED or IN_REVIEW. Update the Jira table and machine-readable snapshot. Preserve existing test IDs, outcomes owned by FAST and unrelated Jira text. |
| 5. Confirm merge | Authorized reviewer or approved repository workflow | Record review evidence and merge reference for each active implementation. Recompute statuses, publish the next revision and update the snapshot pointer. A generated PR, a Done task and a FAST pass cannot individually establish a reviewed merge. |
| 6. Reconcile | Dashboard service | Validate each selected Jira snapshot, recalculate metrics, correlate FAST results at the requested build and environment, and show conflicts, unknowns and source links. The dashboard has no Jira write responsibility. |

Run steps 2–5 outside the dashboard project using existing approved permissions. They are a producer contract for repository automation sessions. Do not start discovery across 200+ repositories from the dashboard planning session. Start with one component.

#### Jira task contract

Keep the table readable for reviewers. Use a structured, versioned JSON attachment as the preferred machine input where enabled. Each update represents the **complete current inventory** for the component. Preserve the earlier versions for historical review. The example files use synthetic IDs. For a standalone copy of this document, open the [coverage examples on GitHub](https://github.com/AykhanGuluzade/java-playwright-copilot/tree/main/prompts/assets/omc-quality-intelligence/coverage).

- [Example Jira task and producer instructions](./assets/omc-quality-intelligence/coverage/jira-task.md)
- [Example attachment](./assets/omc-quality-intelligence/coverage/automation-coverage.json) and [JSON Schema](./assets/omc-quality-intelligence/coverage/coverage.schema.json)
- [Normalized FAST fixture](./assets/omc-quality-intelligence/coverage/fast-normalized.json) for joining scenarios. It illustrates the internal model only. Verify the actual source API before binding it.

Example reviewer table for DEMO-101, revision 3. Use the same data to populate the table, optional Jira roll-up fields and attachment.

| Method | Route | Required checks with merged tests | Linked scenarios and state | Endpoint status |
| --- | --- | --- | --- | --- |
| GET | `/customers/{id}` | 2/2 | SC-01 and SC-02 merged | AUTOMATED |
| POST | `/customers` | 1/2 | SC-03 merged, SC-04 generated | PARTIAL |
| DELETE | `/customers/{id}` | 0/1 | None | PENDING |

**Snapshot selection.** Maintain the authoritative Jira issue ID for each component. Within its dedicated automation section or configured custom fields, store schema version, monotonically increasing revision, selected attachment ID and analyzed commit. The issue key is a human-readable reference. A rename needs a reviewed alias. Store the attachment under a revisioned name such as `automation-coverage-r0003.json`. Resolve the selected ID from that issue's own attachment metadata. Never fetch arbitrary URLs or guess the correct file from upload time.

The publisher re-reads the issue and base revision before updating, uploads the complete attachment, then updates the human summary and revision pointer together. Serialize updates to the same component. Stop on competing edits, leave unrelated fields intact and verify the saved ID and revision. An uploaded but unselected file has no effect. The dashboard should recheck the pointer after download. Deduplicate identical content, reject reuse of one revision with different bytes and prevent old retries from replacing a newer revision.

**Fallback.** If attachments are unavailable, configure one structured JSON field or a labelled JSON block in the task using the same schema. Parse the appropriate [Jira Cloud document format](https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/). If only tabular data exists, support a reviewed deterministic column mapping with one record per endpoint and explicit identifiers. Show available counts as reported until check, review and merge evidence is sufficient. Never infer confirmed coverage from prose, inferred titles or a percentage pasted into Jira. No second inventory spreadsheet is required.

**Validation.** Apply a configured size limit and schema allowlist before ingestion. Check issue, application, component and repository against the approved mapping. Require unique method, version and normalized path within the component. Preserve literal route segments and normalize equivalent path variables through a documented policy. Keep different verbs distinct. Reject duplicate endpoint and scenario keys, broken references, conflicting aliases, duplicate check IDs, exclusion collisions, invalid states and conflicting revisions. Enforce one disposition per category per endpoint, either required checks or an approved exemption. All in-scope endpoints need at least one required check to be assessed. Missing decisions are unknown. Validating a reference string cannot establish review. Require trusted Jira approval evidence for the selected revision, the component inventory and the checks it declares.

A failing validation quarantines that revision for the affected component. Keep the last accepted data visibly stale and alert the owner. Never silently remove a component from the scope. Missing, unreadable, unreviewed or stale inventories receive an explicit reason and cannot produce a fresh green indicator.

#### How coverage is calculated

The endpoint denominator is every in-scope operation in the approved, versioned Jira inventory, including rows with no tests. Exclude a route only with an approved scope decision. Each check is one required behavior. Decide applicable checks **before** test generation. Categories are positive, negative, authorization, boundary and schema validation. Multiple checks may belong to a single category. Exemptions need a reason and reviewer reference. Do not shrink the required set to match what Devin generated.

For each eligible check, count it once if at least one active, reviewed, merged scenario explicitly asserts it. Fixture and cleanup calls earn no credit. A scenario can verify multiple checks if each link is reviewed. Multiple scenarios linked to one check cannot inflate its weight.

| Endpoint state | Rule |
| --- | --- |
| AUTOMATED | All applicable required checks have confirmed implementations. This means complete against the approved checklist only. |
| PARTIAL | At least one but fewer than all applicable checks have confirmed implementations. |
| PENDING | The reviewed inventory confirms zero eligible implementations. Generated-only scenarios appear in the pipeline counts. |
| UNKNOWN | Scope, checklist or implementation evidence is insufficient to classify the endpoint. This state is derived by the dashboard. |

Compute states independently of Jira's declared totals. Report mismatches for correction. Do not promote an endpoint on an unsupported summary. Separate test lifecycle (GENERATED, IN_REVIEW, MERGED, RETIRED) from execution history (observed, outcome, time). A previously passing test can fail later while staying merged. A retired test no longer contributes to current implementation coverage. Preserve historical snapshots.

| Measure | Formula for a complete, approved scope |
| --- | --- |
| M13 · Full endpoint coverage | AUTOMATED endpoints / in-scope endpoints. |
| M14 · Any endpoint automation | (AUTOMATED + PARTIAL) / in-scope endpoints. |
| M15 · Required check coverage | Confirmed implemented checks / applicable required checks. Filter both sets by category for positive, negative, authorization, boundary or schema coverage. |
| M16 · Mapped endpoint execution | Distinct endpoints with a verified link to an eligible scenario run / in-scope endpoints for that same build, environment and time window. |
| M17 · Scenario execution | Distinct expected, merged scenarios with an eligible terminal attempt / all distinct merged scenarios expected in the selected suite and build. |
| M18 · Generation pipeline | Unique logical scenario IDs by current lifecycle state. Report generated-only, in-review, merged and retired separately. Count each ID once per component, even when several endpoints link to it. |
| M19 · Inventory completeness | In-scope components with a current, independently reviewed endpoint inventory / all components in the approved roster. List missing or stale component tasks. |

M02 measures components with at least one confirmed check. It does not describe endpoint completeness. A single endpoint may be PARTIAL even when its component is onboarded. M05 measures run outcomes only. For manual case automation and UI journeys, use their own approved populations and reviewed links. Never use an endpoint denominator for UI coverage.

**Unknown scope.** Show an explicitly labelled subtotal for reviewed components, its denominator and the number still unassessed. Suppress the overall percentage when component inventories, required checks or essential evidence for that metric are incomplete. A missing FAST connection suppresses execution claims only. A known inventory with no automated checks is 0%. An empty denominator is N/A. Aggregate by summing distinct eligible counts across components. Never average component percentages.

#### Matching FAST to Jira

1. For each requested component and release, select the reviewed snapshot applicable to the deployed revision. Use an approved build mapping to identify that revision. Do not apply today's test inventory retroactively to an older build. Allow current design coverage to display independently when build mapping is unavailable.
2. Prefer a stable scenario ID carried through a feature tag or test identifier that FAST actually exposes. Otherwise use a reviewed Jira crosswalk from FAST project, suite and source key to the component-scoped scenario ID. If no reliable match exists, preserve FAST aggregates and flag the join as unknown. A name alone is insufficient.
3. Start with the approved endpoint list, then left join required checks, linked scenarios and eligible FAST attempts. Filter FAST by application, suite, build, environment and time before joining. Deduplicate overlapping pages and retries. Keep unexecuted targets visible. Count only PASSED or FAILED as executed for these examples. Apply section 8.1 to the latest attempt at the correct grain.
4. For a Scenario Outline, retain stable example-row identity where available. Count the logical scenario once for design. If multiple rows are mandatory, require evidence of all expected rows for completion and flag partial execution. Distinguish “no run in this build” from “never observed within retained history”.
5. Report M16 as mapped execution. A failed scenario could stop before reaching an HTTP call. Verified HTTP activity requires separate request evidence and is unavailable in this MVP. No additional agent, gateway or reporter is required.

**Acceptance example.** For the table above, assume B42 SIT is mapped to the reviewed snapshot and the three merged scenarios are expected. FAST contains passes for SC-01 and SC-02 on B42 and a pass for SC-03 only on B41. SC-04 is generated. No check for DELETE is implemented.

| Result | Expected |
| --- | --- |
| Component adoption and inventory completeness | Both 1/1 |
| Full endpoint coverage | 1/3 = 33.33% |
| Any endpoint automation | 2/3 = 66.67% |
| Required check coverage | 3/5 = 60%. Schema validation is 0/1. Boundary is N/A. |
| Mapped endpoint execution | 1/3, because the two applicable runs map to the same GET endpoint |
| Merged scenario execution | 2/3 |
| FAST pass rate | 2/2 = 100% |
| Lifecycle counts | Three merged and one generated-only. No in-review or retired tests. |

After SC-04 is reviewed, merged and included in the next approved snapshot, full coverage becomes 2/3 and check coverage becomes 4/5. B42 history stays unchanged. Adding a new reviewed operation with zero tests then increases the denominator to four. When a route disappears between scans, require an explicit reviewed removal before shrinking scope.

**Refresh and independent review.** Re-run discovery on route-affecting changes and periodically under an agreed owner schedule. Record the analyzed commit, inventory review reference, source time and per-component freshness. With only Jira and FAST, the dashboard cannot independently detect every repository change. Flag an overdue inventory, an unmapped deployed revision or a reported change awaiting rescan. Never present a time-based freshness indicator as proof that all endpoints were discovered.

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

Use the following synthetic case for a separate release demonstration. All identifiers and timings are illustrative. Assume a complete, fresh feed after the grace period. All checks below are required and the release manifest maps the application to build B42. There are three independently reviewed API components. The Automated column indicates reviewed, merged checks. The scope contains two UI journeys.

| Check | Scope item | Jira work | Automated | Target build and environment | Evidence |
| --- | --- | --- | --- | --- | --- |
| C1 | API A | T1 Done | Yes | B42 SIT | Attempt 1 failed, attempt 2 passed. Attempt 2 is delivered twice. |
| C2 | API B | T2 Done | Yes | B42 SIT | Failed. |
| C3 | API C | T3 In progress | No | B42 SIT | Missing. |
| C4 | UI J1 | T4 Done | Yes | B42 SIT | Passed only on B41. |
| C5 | UI J2 | T5 In progress | No | B42 SIT | Missing. |

Expected output for B42 SIT with explicit links from each task to its check and no other blockers.

- Delivery is 3/5. API component adoption is 2/3. UI coverage is 1/2. API execution adoption is 2/3.
- Latest results show one pass, one failure and three missing checks. Pass rate is 1/2. The repeated C1 record changes no total.
- T4 alone is completed without current evidence. T2 has failing evidence. The custom metric above is 2/3. Readiness is BLOCKED.
- If C2 subsequently passes, pass rate becomes 2/2 but readiness remains REVIEW NEEDED. B41 never satisfies B42. Only a complete passing roster can yield READY FOR REVIEW.
- Repeat with the FAST partition unavailable. Do not report T4 as a confirmed gap based on an incomplete feed. Retain the last known results with a freshness warning.

## 10. Proposed dashboard API

Use a versioned, same-origin HTTPS API. These are **new dashboard routes**. They are independent of the Jira and FAST upstream routes. Commit the dashboard API contract and example payloads before parallel UI and backend work. Maintain compatibility within the major version.

| Route under `/api/v1` | Purpose |
| --- | --- |
| `GET /overview`, `GET /trends` | Scoped cards, status distribution, historical points and data freshness. |
| `GET /applications`, `GET /repositories`, `GET /scope-items` | Discover accessible units, active scope, owners, versions and mapping health. |
| `GET /tests`, `GET /executions`, `GET /executions/{id}` | Catalog, execution summaries, individual attempts and permitted links. |
| `GET /coverage`, `GET /coverage/targets` | Select a measure from M02–M04 or M13–M19. Include coverage state, category, reviewed counts, generation and merge states, execution evidence and unknown reasons. |
| `GET /components/{id}/inventories`, `GET /components/{id}/inventories/{revision}` | View Jira source, revision history, exclusions, mapping conflicts, age, verification evidence and endpoint differences. |
| `GET /traceability`, `GET /work-items`, `GET /issues` | Filter incomplete chains, delivery states, defects and risks. |
| `GET /readiness`, `GET /gates/{id}/evidence` | Evaluate an explicit build or release manifest and return the decision trace. Never silently substitute the most recent passing release. |
| `GET /metrics`, `POST /metrics/preview`, `POST /metrics`, `POST /metrics/{id}/versions` | Discover approved measures, evaluate drafts with bounded cost, publish or revise typed definitions. |
| `GET /layouts/me`, `PUT /layouts/me` | Persist personal card ordering, grouping, chart type and filter defaults. |
| `POST /imports/preview`, `POST /imports/{id}/apply` | For approved local configuration only, validate imports and present additions, updates, exclusions, reference errors and collisions. Apply the same validated content and catalog version atomically. Never override Jira coverage snapshots. |
| `GET /mappings`, `POST /mappings`, `PATCH /mappings/{id}` | Maintain effective-dated source relationships with validation, preview and audit. |
| `GET /sync/jobs`, `POST /sync/jobs` | View health and enqueue an authorized bounded refresh. Return job ID and 202. |
| `POST /gates/{id}/exceptions`, `POST /reviews` | Record scoped human decisions, expiry and supporting references only when policy permits. |
| `POST /exports`, `GET /exports/{id}` | Generate a scoped CSV, check authorization again on download and expire it under approved policy. |

Prefer stable IDs, ISO 8601 timestamps with offsets, UTC serialization, cursor pagination with stable tie-breaks, allowlisted sort keys and consistent errors with a safe message, code, field errors and correlation ID. Use optimistic concurrency for configuration and idempotent submissions for jobs and imports. Reject invalid combinations of environment and build. Return a clear reason when a field is unavailable. All links must use approved destinations.

Example for the reviewed Jira snapshot DEMO-101 revision 3 in section 8.4. The selected release maps B42 to the same component revision.

```http
GET /api/v1/coverage?applicationId=DEMO&measure=mapped_operation_execution&buildId=B42&environment=SIT
```

```json
{
  "measure": "mapped_operation_execution",
  "scopeVersion": "demo-1",
  "mappingVersion": "map-1",
  "inventory": {"issueKey": "DEMO-101", "revision": 3, "componentId": "CUSTOMER-API"},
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
| P0 · parent | Planning approval | Record architecture, owner decisions, invariants, metric definitions and the coverage snapshot schema and sanitized example contracts in `docs/` and `contracts/`. | Confirm source capability matrix, screen access and example arithmetic. |
| P1 · foundation | P0 | Set up Spring Boot and React shells, build checks, PostgreSQL migrations, identity boundary and local fixture profile. Single owner of root build files. | Clean checkout builds and runs. Production profile rejects seed data. |
| P2 · coverage pilot | P1 | Implement snapshot validation, reviewed Jira inventory storage, scenario matching and endpoint calculations using section 8.4 fixtures. | Reconcile M13–M19. Confirm generated-only checks earn no credit. |
| P3 · UI pilot | P1 | In `frontend/`, build navigation, overview, coverage drill-down and evidence drawer using P0 fixtures. | Confirm keyboard access, mock states and screenshot comparison. May overlap P2. |
| P4 · FAST | P2 | Implement FAST adapter and fixture contract tests inside its package. Use approved documentation for any live binding. | Replay and corrections are idempotent. Validate scenario identity with a sanitized example or flag the adapter as fixture-only. |
| P5 · Jira | P2 | Implement Jira search, snapshot selection, attachment read, approved field fallback and issue history within the Jira adapter. | Demonstrate restricted access, duplicate revisions, stale snapshots, missing inventories and summary conflicts. May overlap P4 with stable contracts. |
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
| A01 · Scope | Include a component with no task in the roster. M19 reports it missing. The overall endpoint percentage is unavailable. A registered endpoint with an approved empty test mapping remains in the denominator. |
| A02 · Endpoint inventory | Reproduce section 8.4 from the Jira snapshot and FAST fixture. Verify 1/3 full, 2/3 any, 3/5 required checks, 1/3 mapped execution and 2/2 passes. Add a zero-test endpoint and verify the denominator grows. |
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
| A13 · Revision safety | Replay the selected attachment, upload an unselected draft, replay an older revision, then reuse a revision with altered content. Verify idempotency, rejection, alerts and intact history. Repeat using a structured field. |
| A14 · Merge and review | Generate SC-04, review it, then record a merge in a new inventory. Only the approved merge changes confirmed coverage. A removed endpoint needs a reviewed scope change. |
| A15 · Discovery quality | Simulate an omitted route, a summary that overstates coverage and an unapproved category exemption. Require reconciliation, traceability to source and independent approval before accepting the revision. |
| A16 · Source independence | With FAST unavailable, show valid Jira coverage and flag execution metrics stale. With Jira unavailable, keep FAST outcomes distinct and suppress unsupported current coverage or joined claims. Verify that the dashboard makes no external repository or Swagger calls. |

**Evidence for each PR.** Provide a concise change summary, checks executed, results and links to permitted artifacts. Include screenshot comparisons for UI changes and before/after calculations for metric changes. Report every skipped check and its reason. A successful build alone does not constitute acceptance.

**MVP readiness review.** Require the applicable acceptance cases to pass, source owners to confirm mapping semantics, a named operational owner and a reviewed list of limitations. If only synthetic data is available, label the milestone “demonstration complete, live validation pending”. Keep formal approval separate from computed dashboard state.

## 14. Decisions to resolve

| Priority | Decision and proposed owner | Safe default while pending |
| --- | --- | --- |
| Before coverage sign-off | Automation lead and API owners confirm the unit behind 75, the component roster, independent discovery review, route normalization, expected check categories and acceptable merge evidence. | Use the reviewed synthetic Jira task. Withhold unsupported portfolio percentages. |
| Before live FAST integration | FAST owner provides sanitized scenario payloads with retry, outline and failure examples, identity fields, build/environment semantics, pagination and permitted access. | Use the synthetic manifest and adapter. Suppress unmappable joins. |
| Before live Jira integration | Jira owner confirms project filters, task selector, snapshot pointer, attachment or structured field availability, resolution mapping, visibility and reviewer authority. | Validate fixtures first. The dashboard remains read-only. |
| Before readiness sign-off | Release lead confirms Eirene criteria, mandatory suites, acceptable freshness, deployment linkage, waiver authority, sign-off record and runner ownership. | Treat all proposed policies as unconfigured until approved. |
| Before hosting | Platform team confirms repository structure, approved versions, identity integration, database, deployment pipeline, storage, access and retention. | Keep the pilot local with synthetic data. No infrastructure changes. |
| Later integration | Test management owner confirms migration timeline, ID crosswalk and any mandatory reporting during transition. | Preserve system-qualified case IDs and evidence links. |

**First action for Devin.** Return the planning deliverables in section 1. Prioritize one real question for the owner — which stable identifier can connect a FAST execution to a reviewed feature scenario? The Jira inventory and scenario mapping pilot can proceed with synthetic identifiers after approval.
