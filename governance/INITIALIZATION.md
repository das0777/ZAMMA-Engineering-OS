# CTO Initialization Procedure

Run this when the operating system is added to a new client repository.

## Stage 1 — Inspect only
1. Confirm repository root and current branch.
2. List existing instructions, source folders, docs, tests and configuration files.
3. Read existing `CLAUDE.md` and README before proposing edits.
4. Identify language, frameworks, package managers, database and build/test commands from actual files.
5. Inspect available Claude Code agent capabilities and report whether Agent Teams, subagents or another mode is available.
6. Read the approved PRD and any client-provided architecture or system inventory.

Do not modify or delete existing files during this stage.

## Stage 2 — Understand the project
Create a short discovery report:
- Client and business context.
- User groups and user journeys.
- Existing systems and integration constraints.
- Required features and non-functional requirements.
- Data classes and sensitive information.
- Stakeholders and approval boundaries.
- Scale assumptions and peak-load conditions.
- AI use cases and deterministic alternatives.
- Unknowns, assumptions and risks.

Separate source facts, Founder statements, assumptions and recommendations.

## Stage 3 — Propose setup
Show the Founder:
- Proposed project folder structure.
- Memory files to create or adapt.
- Agent roles and actual coordination mode.
- Task tracking approach.
- Decision and approval process.
- Initial architecture deliverables.
- Any new tools, dependencies or costs.

Explain each item in plain English. Ask for approval before material changes.

## Stage 4 — Initialize after approval
Create/adapt only the files needed:
- `project-memory/project-context.md`
- `project-memory/decisions.md`
- `project-memory/assumptions.md`
- `project-memory/change-history.md`
- `project-memory/risk-register.md`
- `project-memory/open-issues.md`
- `project-management/task-board.md`
- `project-management/requirements-tracker.md`
- `project-management/agent-assignments.md`
- `docs/architecture/` documents as required
- session and agent activity folders as required

Use templates in `templates/`.

## Stage 5 — Confirm
Report:
- Files created and changed.
- Existing files preserved.
- Agent mode available and configured.
- PRD understanding and open questions.
- Decisions awaiting Founder approval.
- Tests or checks run (if any).
- Next recommended action.

Do not begin substantial implementation until the Founder approves the proposed architecture and scope.


## Stage 2A — Create the incremental build plan
Before substantial implementation, create a full development roadmap from the PRD:
- Break the application into logical, demonstrable milestones.
- Prefer end-to-end vertical slices where practical.
- Map every requirement to one or more milestones.
- Identify dependencies and sequencing.
- Define milestone outcomes, exclusions, tasks, acceptance criteria and tests.
- Define Founder test steps and a demo environment for each milestone.
- Identify security, privacy, safety and integration checks.
- Explain the roadmap in plain English.
- Obtain Founder approval of the roadmap and explicit authorization for the first milestone.

The roadmap approval does not automatically authorize all milestone implementation.

## Stage 2B — Set up milestone tracking
Create/adapt:
- `project-management/development-roadmap.md`
- `project-management/milestone-board.md`
- One milestone card per active milestone using `templates/MILESTONE_CARD.md`.

Do not start substantial coding until the roadmap is reviewed and the first milestone is authorized.
