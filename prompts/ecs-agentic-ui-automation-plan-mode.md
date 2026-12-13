# ECS-Based Agentic UI Automation POC — Short Devin Plan Mode Prompt

## Setup

1. Place the entire [POC specification](./ecs-agentic-ui-automation-poc.md) at `docs/agentic-poc/POC-SPECIFICATION.md` on the existing `feature/ecs-agentic-ui-automation-devin` branch in the target automation repository.
2. Select that repository and branch in Devin. Paste only the Plan Mode block below.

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
- Each child hands back phase commit SHAs and evidence.
- Maintain persistent knowledge transfer through Git.
- Optimize ACU consumption.

The primary success milestone is Phase 3:
Agentic UI Exploration and Reusable Devin Skill.

Use only the existing branch feature/ecs-agentic-ui-automation-devin.
Do not create branches or child PRs. Plan one final parent PR.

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
validating the preceding commits, deliverables and evidence.

Ensure every child session reads the relevant sections
of the POC specification and previous implementation
findings.

Use only the existing branch feature/ecs-agentic-ui-automation-devin.
Allow one writer at a time. Each child pushes phase commits
and reports its SHAs. Do not create branches or child PRs.
Open or update one final parent PR for review. Leave it unmerged.

Proceed autonomously within the approved scope.
Escalate genuine blockers and required permissions.

Maintain progress documentation and prioritize
Phase 3 as the primary success milestone.
```
