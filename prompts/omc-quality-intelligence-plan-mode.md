# OMC Quality Intelligence Platform — Devin Plan Mode

Copy the block into Devin Plan Mode. Keep the [full spec](./omc-quality-intelligence-spec.md) with its assets. If copied into a target repository, change the path from `prompts/` to `docs/` as appropriate.

```text
Read prompts/omc-quality-intelligence-spec.md and inspect the 10 UI references. Plan an OMC dashboard for 200+ repos using Spring Boot, React/TypeScript, PostgreSQL, OpenShift and Lightspeed.

MVP sources only: Jira Cloud for Devin-maintained endpoint inventories and reviewed, merged coverage per component, FAST for scenario executions. No Swagger dependency. Validate the examples in sections 8.4 and 9.

Plan small PRs and at most two concurrent child sessions. Flag unknowns. Wait for approval before coding or launching sessions.
```

## Dashboard prototype

All screens use sample records. The integrations described in the prompt are proposed work. Select a screenshot to open it at full size.

[![Automation overview with coverage trends, test types and deployment gates](./assets/omc-quality-intelligence/automation-overview.jpg)](./assets/omc-quality-intelligence/automation-overview.jpg)

## Deployment gates

[![Readiness by build with Dev, SIT, UAT and local checks](./assets/omc-quality-intelligence/deployment-gates.jpg)](./assets/omc-quality-intelligence/deployment-gates.jpg)

## UI gallery

| Test inventory with implementation status and the latest execution result | API and UI coverage by area, repository and owner |
| --- | --- |
| [![Test inventory with implementation status and the latest execution result](./assets/omc-quality-intelligence/test-inventory.jpg)](./assets/omc-quality-intelligence/test-inventory.jpg) | [![API and UI coverage by area, repository and owner](./assets/omc-quality-intelligence/coverage.jpg)](./assets/omc-quality-intelligence/coverage.jpg) |

| Requirements linked to manual cases and automated tests | Repository ownership and automation status |
| --- | --- |
| [![Requirements linked to manual cases and automated tests](./assets/omc-quality-intelligence/traceability.jpg)](./assets/omc-quality-intelligence/traceability.jpg) | [![Repository ownership and automation status](./assets/omc-quality-intelligence/repositories.jpg)](./assets/omc-quality-intelligence/repositories.jpg) |

| Execution backlog grouped by task status | Defects and risks by priority, environment and owner |
| --- | --- |
| [![Execution backlog grouped by task status](./assets/omc-quality-intelligence/execution-backlog.jpg)](./assets/omc-quality-intelligence/execution-backlog.jpg) | [![Defects and risks by priority, environment and owner](./assets/omc-quality-intelligence/defects-risks.jpg)](./assets/omc-quality-intelligence/defects-risks.jpg) |

| Automation strategy and decisions under review | Reusable test templates for API, UI, contract and local checks |
| --- | --- |
| [![Automation strategy and decisions under review](./assets/omc-quality-intelligence/strategy.jpg)](./assets/omc-quality-intelligence/strategy.jpg) | [![Reusable test templates for API, UI, contract and local checks](./assets/omc-quality-intelligence/templates.jpg)](./assets/omc-quality-intelligence/templates.jpg) |
