# ZAMMA Engineering Operating System

A reusable, repository-backed operating system for delivering applied-AI projects as a Forward Deployed Engineer (FDE).

## What this is

This repository kit establishes:
- A human Founder / Product Owner / Lead FDE as the business and product authority.
- A CTO agent as the technical lead and coordinator.
- Specialist AI coding agents for architecture, backend, frontend, AI engineering, and QA/security.
- A human DevOps colleague who receives the approved repository and handles production deployment and ongoing infrastructure operations.
- Persistent project memory, decision provenance, task tracking, risk tracking, engineering documentation, and Founder knowledge transfer.
- Incremental, milestone-based delivery with Founder test packs and explicit acceptance gates.

It is designed around the five enterprise scenarios in the supplied *FDE System Design: Conversational Agent Scenarios* document:
1. Large-bank AI-first contact center.
2. Hospital-network patient journey agent.
3. Multi-tenant enterprise agent platform.
4. Three-sided marketplace agents.
5. Enterprise knowledge and action copilot for a global manufacturer.

The kit is reusable beyond those five scenarios. Treat scenario playbooks as starting points, not as assumed requirements for every client.

## Start using it

1. Copy the contents of this kit into the root of a new client repository.
2. Read and adapt `CLAUDE.md` to the actual project. Preserve any useful existing instructions.
3. Put the approved client PRD at `docs/business/PRD.md`.
4. Open the repository in VS Code with Claude Code.
5. Ask Claude Code to run the initialization process in `governance/INITIALIZATION.md`.
6. Review and approve the proposed architecture, agent setup, and memory structure before substantial implementation.
7. Keep project records in the repository and commit appropriate documentation changes.

## Important distinction

This kit defines roles and working procedures. It does not guarantee that Claude Code will create or coordinate independent agents automatically. The CTO must inspect the installed Claude Code version and available features, then use supported Agent Teams, subagents, or a clearly disclosed manual fallback.

## Core operating rules

- The Founder is the final authority for business goals, product scope, commercial commitments, and high-impact decisions.
- The CTO is accountable for technical execution within delegated authority.
- Specialist agents work within explicit scopes and approved interfaces.
- The Founder must understand what is being built, where it lives, why it works that way, what it costs, and what risks remain.
- No production deployment is performed by the CTO unless separately and explicitly authorized. The normal handoff is through the repository to the human DevOps colleague.
- Never invent approvals, test results, agent activity, compliance status, or completed work.

## Folder guide

- `CLAUDE.md`: main project instructions and CTO operating contract.
- `agents/`: role cards for the CTO and specialist agents.
- `governance/`: approval rules, communication rules, initialization and operating procedures.
- `templates/`: reusable records for decisions, tasks, risks, sessions, architecture, integrations, milestones, Founder tests and handoff.
- `governance/INCREMENTAL_DELIVERY_POLICY.md`: mandatory milestone-by-milestone build and acceptance process.
- `playbooks/`: scenario-specific design prompts and safety considerations.
- `project-memory/`: created per client project; persistent context and history.
- `project-management/`: created per client project; task and requirement tracking.
- `docs/`: client PRD and technical documentation.

## Suggested initial repository layout

```text
client-project/
├── CLAUDE.md
├── README.md
├── agents/
├── docs/
│   ├── business/
│   │   └── PRD.md
│   ├── architecture/
│   ├── engineering/
│   └── client-explanations/
├── governance/
├── playbooks/
├── project-memory/
│   ├── project-context.md
│   ├── decisions.md
│   ├── assumptions.md
│   ├── change-history.md
│   ├── risk-register.md
│   ├── open-issues.md
│   ├── session-summaries/
│   └── agent-activity/
└── project-management/
    ├── task-board.md
    ├── requirements-tracker.md
    └── agent-assignments.md
```

Do not create empty documentation just to satisfy a folder diagram. Create files when the project needs them, and explain why.


## Incremental development model

Do not build the entire application in one prompt. The CTO must first create a complete roadmap, then implement one authorized milestone at a time. Each milestone must produce a demonstrable result, have acceptance criteria and QA evidence, include a Founder test pack, and receive explicit Founder acceptance before proceeding. See `governance/INCREMENTAL_DELIVERY_POLICY.md`.
