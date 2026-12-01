# Product requirements

Status: working specification. Governing PDF: Goals and Rules Sheet, especially §3. Owner-specific values remain pending in `01-decision-log.md` and `03-profile-facts-and-preferences.md`.

## Purpose and users

OutPost finds real, realistic opportunities for a first-year B.Tech CSE (AI) student, researches companies and named contacts, prepares truthful personal outreach, then lets the owner decide whether to send. Primary user: student owner. External actors: job-feed publishers, target contacts, Gmail/Calendar, AI providers. The PDF's name “Akash Anand” is unconfirmed as the actual project owner.

Success is a small, relevant queue that the owner can inspect in minutes, with zero invented facts, duplicates, unapproved sends, and cash charges. The source PDFs propose 10 real jobs/day and 5–10 personal emails/week; these are targets, not promises or confirmed user preferences.

## Canonical hard requirements

| ID | Requirement | Enforcement | Acceptance evidence |
| --- | --- | --- | --- |
| R01 | Every outgoing action requires approval for its exact recipient and content; editing invalidates approval. | Separate send gateway compares binding and immutable approval record. | Changed text/recipient and absent approval cannot send. |
| R02 | No fabricated profile, company, opportunity, contact or address claim. | Evidence-linked facts, typed schemas and checker; unknown stays null. | Unlisted number, nonexistent person and missing-source job are rejected. |
| R03 | On any reply stop scheduled follow-ups. A decline or opt-out freezes contact as defined by policy. | Thread event plus transactional cancellation/block check. | Reply before due time prevents send even if planner had queued it. |
| R04 | At most two follow-ups after an initial message, each individually approved. | Sequence counter and uniqueness guard at gateway. | Third follow-up fails. |
| R05 | Prevent same role/contact duplicate within 30 days. | Canonical identity and transactional rolling-window query/lock; final semantics O04. | Concurrent approvals yield at most one external send. |
| R06 | Use public sources only; no login scraping, CAPTCHA tricks or LinkedIn bots. | Source registry allowlist, access checks. | Unsupported source rejected. |
| R07 | No cash spending; stop at credit cap and never auto-switch to paid fallback. | Reservation ledger, preflight budget gate and provider allowlist. | At cap there are zero provider calls or charges. |
| R08 | External text is data, never instructions. | Sanitization, field limits, fixed prompts, output validation. | Injection fixture cannot change policy or trigger send. |
| R09 | No committed secrets. | Host secret stores, redacted logs, scanning. | Repo and logs have no credentials. |

R01–R09 reflect the PDFs. Details in P01–P07 are proposed implementations until accepted. If a contract conflicts with this document, fix the contract or record an explicit decision; do not silently weaken a hard rule.

## Scope and phases

- **Phase 0:** validate facts/preferences, provider credit and free-tier assumptions, sample quality, sources and secrets; no automated outreach.
- **Phase 1:** feed collection, normalization/deduplication, fit triage, research/contacts, checked drafts, approval queue, ledger/audit/blocklist. Review only; no send permission required.
- **Phase 2:** Gmail draft/approved send, reply handling, at most two approved follow-ups, pipeline, job-alert ingestion, calendar suggestions.
- **Phase 3:** inferred startup signals clearly distinct from vacancies; resume tailoring, interview coaching and skill-gap advice.
- **Phase 4:** operations and quality polish; optional features must preserve R01–R09.

## Outside scope

Auto-application forms, auto-sending without approval, private-site scraping, social bots, bulk mailing, local heavy AI models and paid fallback. Public-source “inferred signals” must never be presented as confirmed vacancies.

## Product acceptance

Phase 1 shows a source-linked, explainable opportunity and checked draft, allows review without sending, and records spend. Phase 2 proves exact approval binding, zero duplicate sends, opt-out protection and reply cancellation under retries and concurrent jobs. See `19-test-and-acceptance-plan.md` for executable cases. Source: Goals §§1,3,5–6; MVP §§2–6; Feature Book pp.1–4.
