# Scenario Playbook 4 — Three-sided Marketplace Agents

Source scenario: supplied FDE System Design PDF, page 4. Use only when relevant to the actual client PRD.

## Context to investigate
- Buyer, seller and delivery-partner user groups.
- Separate support systems and different data permissions.
- Order, payment, logistics, seller ledger and catalogue microservices.
- Event bus and peak traffic.
- Low-end devices, poor networks, regional languages and voice preferences.

## Candidate capabilities
- Buyer agent for order status, cancellation, returns, refunds and proactive delay notices.
- Seller agent for payouts, catalogue fixes, penalty disputes and analytics.
- Delivery-partner voice agent for address issues, unreachable customers, earnings and emergency support.
- Cross-party coordination for issues that affect more than one party.
- Event-driven proactive outreach.

## Design questions
- Which data may each user group see?
- What is the authoritative source for order, payment, refund and earnings amounts?
- How do events trigger work without duplicate outreach?
- How are concurrent conflicting claims resolved?
- How does the system work on low bandwidth?
- Which emergency paths must work without an LLM?
- How are analytics constrained by row-level permissions?

## Safety and architecture guardrails
- Strict data boundaries; do not expose buyer personal information to sellers or other unauthorized parties.
- Money and eligibility come from authoritative ledgers/services, never model-generated values.
- Use events and workflow state for cross-party coordination rather than relying on agent-to-agent chat as the source of truth.
- Deduplicate events and proactive messages.
- Protect revenue-critical flows during peak load.
- Emergency/SOS path must work without LLM availability and poor network conditions.
- Apply safe analytics permissions and row-level security.

## Stress tests from the source scenario
- Buyer disputes delivery while GPS/photo evidence indicates delivery; both parties contact agents.
- Seller asks for competitor pricing information.
- Refund service latency spikes during a major sale.
- Delivery partner triggers SOS with poor connectivity.

## Strong design direction
Coordinate through events and durable workflow state, keep financial decisions deterministic, enforce data boundaries, and design emergency flows independently of the LLM.
