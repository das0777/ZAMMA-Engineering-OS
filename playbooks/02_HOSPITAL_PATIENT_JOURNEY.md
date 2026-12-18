# Scenario Playbook 2 — Patient Journey Agent for a Hospital Network

Source scenario: supplied FDE System Design PDF, page 2. Use only when relevant to the actual client PRD.

## Context to investigate
- Multiple hospitals and clinics.
- OPD visits and admissions at scale.
- Doctor schedules that change frequently.
- Patients using WhatsApp, voice and caregiver assistance.
- Multiple HIS systems with inconsistent patient identifiers.
- Insurance/TPA portal, billing, pharmacy and lab systems.
- Some systems may expose only a web interface, not an API.

## Stakeholders and outcomes
Consider medical leadership, revenue cycle, nursing, legal/privacy, patients and caregivers. Clarify booking, pre-authorization, denial reduction, follow-up workload, patient access and clinical safety.

## Candidate capabilities
- Booking by specialty, language and insurance network.
- Pre-visit preparation and document collection.
- Structured symptom intake for clinicians, not diagnosis.
- Insurance pre-authorization document collection and status tracking.
- Bill explanation and payment flow.
- Scheduled post-discharge check-ins with nurse escalation.
- Caregiver access only with verified authority and consent.

## Design questions
- How will patient identity be resolved across HIS systems?
- What is the master patient identity strategy?
- How are consent, caregiver authority and access logs stored?
- Which red flags require immediate human escalation?
- What happens if an LLM is unavailable?
- How are multi-day workflows resumed reliably?
- How will portal automation detect UI changes and fail safely?
- Which information may be shown to a caller after identity verification?

## Safety and architecture guardrails
- No clinical diagnosis or treatment advice from the agent.
- Clinical red-flag detection and escalation must be enforced outside the LLM using deterministic safety logic and clinician-approved protocols.
- Resolve identity and authorization before exposing patient data.
- Minimize protected health information sent to AI services.
- Record consent and access where required.
- Provide human fallback for every automated workflow.
- Treat portal UI automation as fragile; monitor for changes and stop safely when uncertain.
- Clinician-review safety evaluations.

## Stress tests from the source scenario
- One patient has multiple IDs across acquired HIS systems.
- A patient says they are fine but reports stopping medication due to dizziness.
- TPA portal UI changes and automation breaks.
- A caller claims to be the patient's son and asks for discharge results.

## Strong design direction
Enforce clinical safety outside the LLM, resolve identity before disclosure, maintain consent and access records, and provide human fallback queues for every automated journey.
