# Scenario Playbook 5 — Enterprise Knowledge and Action Copilot

Source scenario: supplied FDE System Design PDF, page 5. Use only when relevant to the actual client PRD.

## Context to investigate
- Large, multilingual document collections.
- ERP, HR, ITSM, PLM and file repositories.
- Scanned drawings, tables, procedures and engineering specifications.
- Different permissions by country, plant, team and document classification.
- Shared kiosks or mobile devices for workers without corporate email.

## Candidate capabilities
- Permission-aware Q&A with citations.
- Actions in systems such as HR, ERP and ITSM.
- Engineering document search.
- Voice assistant for approved plant procedures.
- Cross-team workflow agents such as onboarding.

## Design questions
- How are source permissions mapped into retrieval?
- How are permissions checked at retrieval and again before an action?
- How are OCR, table extraction, chunking and multilingual indexing handled?
- How quickly are changed documents reflected?
- Which sources require exact verbatim retrieval rather than generated paraphrase?
- How are shared-device identities established?
- How are write actions made idempotent?
- How can observability avoid exposing private employee queries?

## Safety and architecture guardrails
- Never put permissions only in the prompt.
- Enforce access at retrieval and re-check before displaying or acting.
- Respect data residency and export-control restrictions.
- Return safety-critical SOP text exactly where required; do not paraphrase it.
- Separate exact-answer sources from generative answers.
- Use idempotency keys and duplicate protection for ERP/HR/ITSM writes.
- Minimize and protect employee query logs according to privacy requirements.

## Stress tests from the source scenario
- An answer combines documents but the user is not authorized to see one of them.
- An SOP changes but the search index is stale.
- A works council objects to employee-query logging.
- A retry creates duplicate high-value purchase requests.

## Strong design direction
Make retrieval permission-aware, re-check authorization at answer/action time, separate exact safety content from generated answers, and make every consequential write idempotent.
