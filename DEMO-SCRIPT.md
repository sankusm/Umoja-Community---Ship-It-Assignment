# 7-Minute Demo Script

## 0:00–1:00 — Problem and SDG
- State the specific problem this module addresses.
- Identify the SDG agreed by the team.
- Explain who benefits and why the module is needed.

## 1:00–5:00 — Live main flow and one risky rule
- Start from the deployed platform, not a local development server.
- Demonstrate the normal user journey.
- Demonstrate one meaningful edge case/risky rule:
  - Events: final available seat / concurrent RSVP behaviour.
  - Learning: duplicate completion or eligibility/verification rule.
  - Work: matching based on verified skills and authorization.
  - Marketplace: duplicate webhook delivery does not duplicate an order/payment effect.
  - Security: anonymous report storage does not retain reporter-identifying fields in the report record.
- Use synthetic test data. Do not expose real identities, credentials, or confidential reports.

## 5:00–6:00 — Ecosystem integration
- Explain the events emitted/consumed by the module.
- Show how the shared profile or notification system is updated.
- Name the other module/core component that consumes the integration.

## 6:00–7:00 — Team problem-solving story
Use a truthful STAR-style account:
1. Situation: what failed or caused disagreement?
2. Task: what did the team need to achieve?
3. Action: how did you investigate, review, discuss, and resolve it?
4. Result: what changed, and which test or evidence proves the fix?

## Cohort ecosystem handoff
Be ready to perform your assigned step in the shared journey:
1. Register/join community/update skills.
2. RSVP to event.
3. Complete course and verify skill.
4. Match a gig using verified skills.
5. Complete a test purchase and verify seller notification.
6. Submit anonymous report and check status with case code.
7. Officer reviews case; admin audit entry is visible.
