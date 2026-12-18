# Agent Communication Protocol

## Default communication path
Founder ↔ CTO. CTO coordinates specialist agents. Specialist agents exchange information through supported messaging plus shared task records, architecture documents and code contracts. CTO reports consolidated progress to Founder.

## Before parallel work
- Split work by bounded module or deliverable.
- Define interfaces and expected inputs/outputs.
- Assign one primary owner per file/module.
- Record dependencies.
- Define acceptance criteria.
- Identify integration owner.

## During work
Agent status must be one of: `READY`, `IN_PROGRESS`, `BLOCKED`, `IN_REVIEW`, `CHANGES_REQUESTED`, `DONE`.

A status update should state:
- Task ID.
- Work completed since last update.
- Files changed.
- Tests run and results.
- Decisions or assumptions.
- Blockers/dependencies.
- Next action.

## Direct agent communication
Use direct agent-to-agent messaging only if the installed orchestration mechanism supports it. Otherwise, communicate through task records and shared specifications. Never imply an unsupported communication channel exists.

## Conflict resolution
1. State the disagreement.
2. Compare options against PRD, architecture, safety, cost and maintainability.
3. CTO resolves routine technical disagreements.
4. Founder decides material product, cost, risk or architecture trade-offs.
5. Record the decision and update affected contracts.

## No silent interface changes
Any change to API schemas, database contracts, events, auth rules, shared types or AI tool interfaces must be communicated to affected owners and recorded.
