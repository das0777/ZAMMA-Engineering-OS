# Scenario Playbook 3 — Agent Platform Across Multiple Enterprises

Source scenario: supplied FDE System Design PDF, page 3. Use only when relevant to the actual client PRD.

## Context to investigate
- Multiple enterprise customers with custom deployments.
- SaaS, customer VPC and fully on-prem/air-gapped environments.
- Repeated prompts and integrations copied per customer.
- Shared model quotas and noisy-neighbor risks.
- Customer-specific configuration and custom feature requests.

## Candidate platform capabilities
- Declarative, versioned agent definitions: intents, tools, policies and flows.
- Reusable connectors with tenant-specific credentials and field mappings.
- Runtime orchestration, memory, tools and handoff across channels.
- Multi-provider model gateway with per-tenant routing, quotas and customer keys.
- On-prem model support where required.
- Per-tenant evaluation sets, release gates, staged rollout and rollback.
- Traces, failure clustering, cost per tenant, RBAC, audit and retention.

## Design questions
- What is configuration versus custom code?
- How are agent definitions versioned and reviewed?
- How is tenant isolation enforced in data, prompts, sessions, vector stores, logs, credentials and quotas?
- How are noisy-neighbor effects prevented?
- How are provider/model migrations tested?
- How can an air-gapped customer's issue be diagnosed without access to its logs?
- What does an accuracy claim mean and how is it measured?

## Safety and architecture guardrails
- Enforce tenant isolation in application and infrastructure layers, not prompts.
- Use tenant-scoped credentials, quotas, data stores and logs.
- Treat agent definitions as versioned artifacts.
- Require tenant-specific evaluation gates before rollout.
- Avoid customer forks where a reusable extension point is possible.
- Design for the strictest deployment mode that is actually in scope.
- Do not promise an undefined accuracy percentage.

## Stress tests from the source scenario
- A large customer requests a feature that breaks the declarative model.
- A model provider deprecates a model used by many tenants.
- An air-gapped customer reports a bug without shareable logs.
- Sales has promised a specific accuracy figure.

## Strong design direction
Use versioned agent definitions and evaluation gates, enforce isolation at every layer, provide safe model migration, and distinguish standard configuration from custom engineering.
