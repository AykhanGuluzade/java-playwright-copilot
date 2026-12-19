# DEMO-101 · Customer API automation

This synthetic example shows the section to maintain in one Jira task per component. All project keys, approvals and attachment IDs below are illustrative.

## Automation coverage

| Field | Value |
| --- | --- |
| Application / component | DEMO / CUSTOMER-API |
| Repository / analyzed commit | demo-customer-api / demo-revision-42 |
| Inventory snapshot | Schema 1.0 · revision 3 · 2026-12-19 12:00 UTC |
| Active Jira attachment | Example ID 10003 · automation-coverage-r0003.json |
| Inventory approval | demo-inventory-review-3 |
| FAST identity | demo / regression · scenario key mapping below |

| Method and route | Required behaviors and test IDs | Merged checks | Result |
| --- | --- | --- | --- |
| GET /customers/{id} | R1 positive → SC-01, R2 negative → SC-02 | 2/2 | AUTOMATED |
| POST /customers | R3 positive → SC-03, R4 schema validation → SC-04 | 1/2 | PARTIAL |
| DELETE /customers/{id} | R5 authorization → no implementation | 0/1 | PENDING |

| Scenario | Feature | FAST key | Implementation | Review and merge |
| --- | --- | --- | --- | --- |
| SC-01 | customers/read.feature | demo-1 | MERGED | demo-review-7 / demo-merge-7 |
| SC-02 | customers/read.feature | demo-2 | MERGED | demo-review-7 / demo-merge-7 |
| SC-03 | customers/create.feature | demo-3 | MERGED | demo-review-7 / demo-merge-7 |
| SC-04 | customers/create.feature | demo-4 | GENERATED | Awaiting review |

**Reviewer summary.** One of three endpoints is fully automated. Two have some merged automation. Three of five required behaviors are covered. The generated schema check and missing authorization check remain open. No operations are excluded. The [snapshot](./automation-coverage.json) records category exemptions under the example policy.

## Instructions for the component Devin session

Use the following only in a separately authorized component workflow. The dashboard planning session reads this example as reference material.

```text
Inspect the assigned component at the selected commit. Reconcile every effective HTTP method and route with the existing automation task. Include routes with zero tests and flag unresolved routes. Preserve stable IDs and approved scope. Identify gaps before generating checks. Link each scenario to the exact behaviors it asserts. Separate GENERATED, IN_REVIEW, MERGED and RETIRED. Require independent inventory validation and trusted review and merge evidence before confirming coverage.

Prepare the endpoint table and complete JSON snapshot matching coverage.schema.json. Compare against the previous revision. Report added, removed, renamed and ambiguous routes. Update only the designated coverage section and selected snapshot when authorized. Preserve other Jira content. If blocked, return the proposed update and list missing permissions. Never invent approvals or FAST results.
```

For testing the dashboard, load [normalized FAST events](./fast-normalized.json) and map build B42 to demo-revision-42. The two B42 events belong to the same GET endpoint. The B41 event cannot satisfy POST on B42. See the [full planning spec](../../../omc-quality-intelligence-spec.md#coverage-model) for expected values.
