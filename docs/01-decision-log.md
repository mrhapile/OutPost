# Decision log and unresolved questions

Status: working specification, 2026-12-01. `Accepted from source` means the PDFs explicitly require it; it does **not** mean the owner has confirmed a personal fact or a live provider capability. `Proposed safe default` must be confirmed before enabling the affected phase. Record future decisions with date, decision maker, reason, alternatives, consequences and changed documents.

## Accepted from the six PDFs

| ID | Decision | Source | Consequence |
| --- | --- | --- | --- |
| D01 | Human approval is required for every outgoing message and follow-up. Editing after approval requires approval again. | Goals §3; System Design §§5,10 | No outbound execution from an AI node; approval binds exact content. |
| D02 | Only verified profile facts may be stated as facts about the student. Jobs, people, company facts and addresses need provenance. | Goals §3; Templates pp.1,3 | Missing evidence blocks a claim or draft. |
| D03 | Maximum two follow-ups after an initial email; cancel pending follow-ups on any reply. | Goals §3; Templates p.3 | Reply handling fails closed if classification is uncertain. |
| D04 | Public sources only; no behind-login scraping, CAPTCHA bypass, LinkedIn automation, mass mailing or automatic form applications. | Goals §3; Feature Book p.4 | Sources have explicit allowlists and manual social handoff. |
| D05 | No cash charges. Hard cap AI spending, use only allowed free fallbacks, stop at exhaustion. | Goals §6; System Design §§7–9 | No automatic paid fallback or attached payment card. |
| D06 | External text is untrusted data; credentials stay outside Git. | Goals §3; System Design §10 | Typed input and least privilege are mandatory. |

## Proposed safe defaults pending owner review

| ID | Proposal | Reason and affected phase |
| --- | --- | --- |
| P01 | Disable sending until exact sender, recipient, message, approval identity and Gmail reconciliation contract are verified. | A Gmail timeout can leave an unknown send state; Phase 2. |
| P02 | Treat guessed addresses as research leads only. Require a publicly evidenced address or explicit owner confirmation of the exact address before sending. | Resolves no-invented-address tension; Phases 1–2. |
| P03 | Freeze all automated follow-ups on any reply. A later check-in after “not now” is a new, separately reviewed outreach action, never an automatic follow-up. | Resolves template conflict; Phase 2. |
| P04 | Use a dedicated approval and delivery-attempt record, even if this increases the initial eight-table count. | Supports audit, exact binding and retries; Phase 2. |
| P05 | Use 25/25 valid structured outputs for the initial 25-job benchmark because 24/25 is 96%; alternatively enlarge sample to 50 and require at least 49. | Makes the PDF's 98% rule mathematically testable; Phase 0. |
| P06 | Keep Gmail job-alert ingestion, replies, follow-ups and calendar in Phase 2 despite their appearance in the overview diagram. | Follows feature phases; Phase 1 can work without mail permissions. |
| P07 | Use keychain for local development and platform secret stores for hosted execution; no plaintext key file in the repo. | Reconciles setup advice; Phase 0. |

## Owner decisions required before activation

| ID | Question / current value | Blocks |
| --- | --- | --- |
| O01 | Owner identity: PDFs say Akash Anand; current owner not confirmed. Do not substitute another person's details. | Populating profile and sending |
| O02 | Main target, target roles, geography, weekly hours, earliest start, exam blackout dates, stipend, weekly email cap: unknown. | Fit and drafting |
| O03 | Verified facts/projects/links and evidence, exact sender Gmail account, approved contacts/companies blocklist: unknown. | Drafting/sending |
| O04 | Duplicate identity: same person plus same role/company within rolling 30 days? Specify canonical role/contact and whether referrals share the rule. | Phase 2 |
| O05 | What does owner confirmation of a guessed email mean, and may it be sent? Default P02 forbids unconfirmed guess. | Phase 2 |
| O06 | How should “not now” and “not interested” differ for future outreach? Default P03 stops automation; explicit opt-out is permanent. | Phase 2 |
| O07 | Confirm benchmark sample and quality threshold; 80% usable drafts at Phase 1 and 50%+ unedited approvals are distinct metrics. | Phase 0/1 |
| O08 | Credit expiry, exact available credits and currency, approved model IDs/rates, provider privacy/limits, GitHub Student Pack, Supabase/Vercel/Gmail free terms: unverified. | Cloud activation |
| O09 | Exact external access and retention/deletion policy, recipient jurisdiction, privacy notice, and OAuth consent configuration: not specified. | Phase 2 |
| O10 | Whether “Instinct/Instantly” refers to a tool at all: unknown; no integration in MVP. | No MVP block |

No unanswered item should be converted into a guessed value. The owner can approve the full written specification after these critical values are filled. See `23-source-traceability.md` for conflicts.
