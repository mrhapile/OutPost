# Source traceability and reconciliation

Source PDFs are identified by title and page/section. This map links their consequential requirements to canonical docs and test cases. It does not claim that a test has run.

| PDF and location | Requirement or feature group | Canonical Markdown | Verification |
| --- | --- | --- | --- |
| Goals and Rules Sheet pp.1–3 §§1–2 | Goal, target preferences, placeholders | 02, 03, 01 | O01–O03; phase gates |
| Goals §3 rules 1–2 | Exact approval and truthful profile facts | 02, 11, 12, 14 | T01, T03, T14 |
| Goals §3 rules 3–6 | Sourced people/jobs, replies, max two follow-ups, 30-day duplicate | 02, 07, 10, 12, 13 | T04–T09 |
| Goals §3 rules 7–10 | Public access, zero cash, untrusted text, secrets | 02, 08, 16, 17 | T02, T10–T12 |
| Goals §§5–7 | Year-1 score, ₹50 test/₹12,150 proposed credit, fill items | 03, 09, 16, 19, 01 | T03, T10, phase 0 |
| MVP Scope p.1 §§1–3 | Cloud layers, public feeds, four AI jobs | 04, 05, 08, 15, 16, 18 | Phase 1 fake E2E |
| MVP p.2 §§4–7 | Eight tables, safety, phases, footprint/cost estimates | 05, 14, 17, 18, 19 | Schema and phase gates |
| Feature Book p.1 #1–4 | Collector, signal, job-alert reader, fit | 04, 08, 09 | T11, ingestion/triage fixtures |
| Feature Book p.2 #5–12 | Research, contacts, drafting, checker, resume, approval, spend, audit | 04, 10–12, 16, 20 | T01, T03–T04, T10 |
| Feature Book p.3 #13–19 | Pipeline, replies, follow-ups, booking, coach, advisor, review | 04, 13, 20, 22 | T07–T09, T15, phase 3 |
| Feature Book p.4 | Excluded bots, auto-send, heavy local AI, mass email | 02, 17 | T01, T11 |
| System Design pp.1–2 §§1–4 | Requirements, components, trust boundary | 02, 14–18 | T02, T12, T13 |
| System Design p.3 §§5–7 | End-to-end sequence, states, model routing | 06, 07, 12, 15, 16 | T01, T05–T06, T13 |
| System Design p.4 §§8–10 | Cloud stack, failure modes, security | 12, 16–18 | T02, T06, T10, T12–T13 |
| System Design p.5 §§11–14 | Alerts, 25-job benchmark, growth path, open questions | 01, 05, 19, 22 | Phase 0, alerts |
| Data and Email Templates p.1 | Opportunity/company/contact/draft records and statuses | 07, 10, 11, 14 | Schema, T04 |
| Templates pp.2–3 T1–T7 | Outbound content, follow-ups, replies, LinkedIn | 11, 13, 21 | T03–T04, T07–T09 |
| Playbook p.1 §§1–3 | Phase 0 setup and daily/weekly review | 03, 05, 18, 22 | Phase 0/weekly review |
| Playbook p.2 §§4–7 | Outreach priority, incident handling, metrics, month plan | 05, 18, 21, 22 | T06–T10, phase gates |
| Playbook p.3 §8 | First-email review checklist | 20, 21 | Human review rubric |

## Resolved conflicts and remaining source claims

- `role + contact + date` is not a 30-day guard: resolved by accepted O04; T05 covers the guard.
- “Any reply stops” vs “check back in [month]”: accepted P03 makes a later check-in a new approved action; accepted O06 closes the generic-decline role/contact thread, while only explicit “do not contact” creates a permanent person-level block.
- Eight tables omit explicit immutable approvals/delivery attempts: resolved by accepted P04; `14-data-model.md` requires both records.
- Guessed email vs no invented address: accepted P02/O05 distinguishes `owner_confirmed_guess` from `verified_public`; implementation remains pending.
- 98% of 25 means 25/25: accepted P05; O07 separately defines human usability scoring and keeps it distinct from schema validity and unedited approval.
- Overview diagram includes Gmail alerts/calendar while feature phases put them in P2: resolved by accepted P06.
- Mode-600 key-file setup vs keychain/hosted secrets: resolved by accepted P07; operational setup remains pending.
- Phase 1 80% usable and weekly 50% approved unedited are different measures: `22-metrics-and-review.md`.
- Models, costs, quotas, free terms, region and credit lifetime are unverified: O08.
- PDF name, sender and project examples are not confirmed owner data: O01–O03.

The PDF's illustrative Acme and Riya examples are omitted from operative data. No source hard rule is intentionally excluded; changes require an accepted decision record. Source: all six PDFs.

## Owner-approved architecture decision (2026-12-04)

A01 is an owner decision informed by the reviewed public GitHub examples; it is not a PDF-derived requirement. It keeps the PDFs' hard rules intact while making the implementation contract explicit: deterministic orchestration, bounded typed workers, code-owned policy/state/delivery, and constrained parallel research. Canonical definition: `15-api-and-job-contracts.md`; related schema, state, cost, security and rollout docs: `14`, `16`–`19`, `24`; acceptance cases: T20–T24. No behavior is implemented by this documentation update.

## Owner-supplied additions (2026-12-02)

Akash confirmed identity, designated sender and requested apply links, role-specific contacts, relative lead priority, compensation guidance and a later freelance B2C/B2B track. These are recorded in `01`, `03`, `25` and `26`; they extend the original six-PDF scope without changing its hard safety rules. The ₹12,150.00 balance is an observed screenshot value, not verified credit expiry or spending authorization.
