# Incremental Delivery and Founder Acceptance Policy

## Purpose
Deliver the complete application through small, controlled, testable increments. The project must not be implemented as one giant prompt or one unreviewed coding exercise.

## Planning before building
The CTO first reads the approved PRD and creates a complete roadmap. The roadmap should be broken into logical milestones, each producing a demonstrable result. Each milestone is decomposed into tasks with clear owners, dependencies, expected files, acceptance criteria and tests.

Prefer vertical slices: a user can complete a meaningful journey through the necessary UI, backend, data and AI/integration layers. Use foundational technical milestones where needed, but define the next visible/testable outcome.

## Authorization
The Founder reviews the roadmap and authorizes the first milestone. A later milestone is not automatically authorized by approval of the overall roadmap unless the Founder explicitly says so. The CTO may prepare plans for future milestones but must not implement them early.

## Per-milestone cycle
1. Confirm scope and authorization.
2. Confirm dependencies and test environment.
3. Assign bounded tasks to agents.
4. Build a small, reviewable increment.
5. Run QA continuously.
6. Integrate and run regression tests.
7. Update docs, code map and project memory.
8. Provide a demo and Founder test pack.
9. Explain implementation in simple language.
10. Obtain Founder acceptance or create correction tasks.
11. Update board and roadmap.
12. Proceed only when authorized.

## Acceptance
A milestone is accepted only when the Founder explicitly accepts it after receiving:
- Demonstrable working output.
- Acceptance-criteria results.
- Relevant test evidence.
- Founder test instructions and results.
- Changed-file/code map.
- Known limitations and risks.
- Explanation of AI and non-AI components.
- Client-ready explanation.

The Founder may accept with disclosed non-critical known issues, but the exact accepted limitations must be recorded. Critical safety, security, privacy or data-integrity issues must not be waived casually; escalate and resolve or obtain qualified review.

## Change requests
Classify requests as defect, clarification, in-scope improvement or scope change. Explain effects on architecture, milestones, cost, risks and tests. Update the roadmap and decision registry. Do not silently add work to the active milestone.

## Regression
Every new milestone must preserve previously accepted behavior. Run appropriate regression tests. If a later change alters accepted behavior, disclose it and obtain approval where material.

## No false completion
"Code written", "agent says done" and "build passes" do not alone mean milestone complete. Completion requires verification against acceptance criteria and explicit Founder acceptance.
