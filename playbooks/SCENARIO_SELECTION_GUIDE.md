# Scenario Selection Guide

Use the five scenario playbooks as design lenses. Do not assume a new client matches one exactly.

| If the project mainly involves... | Start with |
|---|---|
| Voice/chat/email customer support, authentication, complaints | `01_BANK_CONTACT_CENTER.md` |
| Patient booking, preparation, insurance, discharge and follow-up | `02_HOSPITAL_PATIENT_JOURNEY.md` |
| Reusable agents for many enterprise customers / tenant deployments | `03_MULTI_TENANT_AGENT_PLATFORM.md` |
| Buyers, sellers, delivery partners and shared order journeys | `04_THREE_SIDED_MARKETPLACE.md` |
| Enterprise documents, permission-aware answers and system actions | `05_ENTERPRISE_KNOWLEDGE_ACTION_COPILOT.md` |

A project may combine several patterns. Record which parts apply and which do not.

## Cross-scenario design principles

- Understand existing systems before proposing replacement.
- Map user journeys and stakeholders.
- Design identity and permissions before exposing data.
- Keep high-consequence decisions deterministic and authoritative.
- Use LLMs for language and assistance, not as the final authority for money, permissions, eligibility or clinical safety.
- Provide human escalation with useful context.
- Design degraded-mode behavior and fallbacks.
- Evaluate with realistic examples before scaling.
- Measure genuine task completion and user outcomes, not superficial deflection.
- Record cost, latency, availability and capacity assumptions.
- Treat curveballs as evidence that the design must change, not as prompt patches.
