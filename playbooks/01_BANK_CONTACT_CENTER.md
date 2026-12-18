# Scenario Playbook 1 — AI-first Contact Center for a Large Private Bank

Source scenario: supplied FDE System Design PDF, page 1. Use only when relevant to the actual client PRD.

## Context to investigate
- High-volume voice, chat and email.
- Multiple languages and business lines.
- Core banking, card platform, CRM, contact-center/IVR, fraud, KYC and complaint systems.
- Knowledge content spread across articles, PDFs and agent notes.
- Peak traffic during salary days, month-end and outages.

## Stakeholders and outcomes
Consider CX, CFO, CISO, Compliance, Operations/Workforce Management and IT. Clarify NPS, first-contact resolution, cost per resolved contact, complaint capture, fraud controls, staffing and change management.

## Candidate capabilities
- Low-risk self-service intents.
- Agent assist with transcript, suggested response, next action and summary.
- Risk-based authentication and step-up checks.
- Complaint detection and complete logging.
- Interaction QA and operational analytics.

## Design questions
- Which actions are read-only, reversible or high-risk?
- Which transactions must use deterministic workflows and authoritative banking systems?
- What authentication is required for each action?
- How are complaints captured and audited?
- How are knowledge sources deduplicated, owned, refreshed and cited?
- What is the human handoff context packet?
- What happens during model outage or degraded quality?
- How are model routing, masking, latency and cost measured?

## Safety and architecture guardrails
- The LLM must not decide balances, eligibility, fraud outcomes or transaction authorization.
- Use trusted banking systems and deterministic transaction rules.
- Apply confirmation and step-up authentication for risky actions.
- Keep complaint audit requirements intact.
- Design fallback to human/IVR queues.
- Measure true containment, repeat contacts and customer outcomes, not just deflection.
- Include agent workforce change management; do not frame the system as simply replacing human agents.

## Stress tests from the source scenario
- Only an on-prem/open-weight model is permitted for voice and quality is lower.
- Containment rises but repeat calls also rise.
- An auditor asks for dissatisfied interactions that were not formally logged as complaints.

## Strong design direction
Start with agent assist and low-risk intents, preserve deterministic transaction handling, define clear tool trust boundaries and measure genuine resolution.
