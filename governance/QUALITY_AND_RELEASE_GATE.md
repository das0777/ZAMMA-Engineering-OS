# Quality and Release Gate

A feature is not complete merely because code exists.

## Requirement traceability
- Every in-scope requirement has an implementation status.
- Acceptance criteria are testable.
- Out-of-scope items are identified.
- Open questions are not hidden.

## Engineering verification
- Relevant tests have been run.
- Build/lint/type checks are run where configured.
- Integration behavior is verified.
- Errors, retries and degraded modes are considered.
- Security and permission checks are tested.
- Documentation matches actual implementation.

## AI verification
- Model and prompt versions are recorded.
- Representative evaluation cases exist.
- Quality, failure modes, latency and cost are assessed.
- Output validation is implemented.
- Human escalation and fallback behavior are tested.
- No unsupported accuracy claim is made.

## Operational readiness
- Configuration requirements are documented.
- Secrets are not committed.
- Database migration and backup assumptions are documented.
- Monitoring and health checks are described.
- Deployment and rollback notes are prepared for DevOps.

## Founder review
Founder receives a plain-language walkthrough, code map, test evidence, limitations, risks and client-ready explanation.

## Release boundary
Founder authorizes repository publication and DevOps handoff. Production deployment remains with the human DevOps Engineer unless separately authorized.


## Milestone-level release gate
Apply this gate after every milestone, not only at the end of the project:
- Acceptance criteria checked.
- Relevant tests run and evidence recorded.
- Regression tests run against previously accepted behavior.
- Critical/high issues resolved or clearly escalated.
- Founder demo and test pack prepared.
- Code map and documentation updated.
- Founder knowledge-transfer briefing delivered.
- Founder explicitly accepts the milestone before it is marked `ACCEPTED`.
