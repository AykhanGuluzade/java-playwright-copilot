# ECS-Based Agentic UI Automation POC — Short Devin Plan Mode Prompt

## Setup

1. Copy only the first code block from the [full POC prompt](./ecs-agentic-ui-automation-poc.md) into `docs/agentic-poc/POC-SPECIFICATION.md` in the target automation repository. Leave the approval message out.
2. Replace the project, organization and CI platform placeholders in the private copy. Align the integration branch in the specification with the feature branch you will select in Devin.
3. Commit and push the specification to that branch. Select the repository and branch in Devin, then paste only the first block below into Plan Mode.

## Plan Mode prompt

```markdown
Act as a Principal Software Engineer, Test Automation
Architect and AI Agent Orchestrator.

Read the complete POC specification located in the
selected repository:

docs/agentic-poc/POC-SPECIFICATION.md

Treat this document as the authoritative specification
for the initiative.

Your objective is to plan and subsequently orchestrate
the implementation of ECS-Based Agentic UI Automation
using Devin Managed Sessions.

Read all 21 sections before preparing your plan.

Key requirements:

- Use the existing approved ECS/OpenShift DEV integration.
- Execute Playwright CLI remotely inside ECS.
- Enable autonomous, interactive UI exploration.
- Maintain browser state across remote commands.
- Generate and execute Java Playwright tests.
- No dedicated MCP server.
- No direct application connectivity from Devin's VM.
- Preserve the existing automation framework.
- Use four sequential managed child sessions.
- Each child session must produce its own meaningful PR.
- Maintain persistent knowledge transfer through Git.
- Optimize ACU consumption.

The primary success milestone is Phase 3:
Agentic UI Exploration and Reusable Devin Skill.

Use the currently selected feature branch as the POC
integration branch.

During Plan Mode:

1. Read the complete POC specification.
2. Analyse the existing repository.
3. Investigate available ECS integration capabilities
   through non-mutating discovery.
4. Challenge technical assumptions.
5. Identify dependencies and potential blockers.
6. Prepare the implementation plan according to
   Section 21 of the specification.
7. Define managed child session responsibilities,
   dependencies and acceptance gates.
8. Estimate implementation effort and ACU consumption
   where possible.

Do not modify files, create child sessions, deploy
infrastructure or begin implementation during planning.

If you cannot access the specification, report this
explicitly before proceeding.

Present the complete plan for my review and approval.
```

## Approval follow-up

Send this block in the same parent session only after reviewing and approving the plan.

```markdown
I approve the proposed implementation plan.

Proceed as the parent orchestrator according to
docs/agentic-poc/POC-SPECIFICATION.md.

Start Managed Child Session 1.

Execute subsequent child sessions sequentially after
validating the preceding deliverables and PRs.

Ensure every child session reads the relevant sections
of the POC specification and previous implementation
findings.

Ensure each child session opens its own meaningful PR
containing its deliverables.

Proceed autonomously within the approved scope.
Escalate genuine blockers and required permissions.

Maintain progress documentation and prioritize
Phase 3 as the primary success milestone.
```
