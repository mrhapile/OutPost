# Decision log and unresolved questions

Status: working specification, updated 2026-12-04. `Accepted from source` means the PDFs explicitly require it; it does **not** mean the owner has confirmed a personal fact or a live provider capability. Record accepted owner decisions, proposals, and open questions separately. A decision here does not mean its planned behavior has been implemented.

## Owner-confirmed architecture decision (2026-12-04)

| ID | Decision | Alternatives considered | Reason and consequence | Affected documents |
| --- | --- | --- | --- | --- |
| A01 | Use one deterministic, persisted pipeline orchestrator with bounded, typed AI workers for triage, research summarization, drafting, and quality critique. No open-ended agent planning or agent-to-agent delegation. Public source retrieval, filtering, deduplication, policy enforcement, state changes, budgets, approvals, and delivery remain code-owned. Run company research and contact research in parallel only after company identity is normalized; draft and QA remain dependency-gated. AI workers cannot approve or send. | Autonomous supervisor that plans/dispatches agents; free-form agent collaboration; fully sequential workers. | The workflow is auditable and resumable; only independent work is parallelized. The exact approval and no-invented-facts rules remain enforced outside model judgment. This is a design decision, not implementation status. | `15`, `14`, `16`–`19`, `24`; behavior references in `06`, `09`–`12`, `20` |

## Owner-confirmed Phase 0 setup decision (2026-12-04)

| ID | Decision | Alternatives considered | Reason and consequence | Affected documents |
| --- | --- | --- | --- | --- |
| A02 | Use the documented stack for local preparation: Next.js owner UI, Python runner, and Supabase for database/auth. Vercel and GitHub Actions remain deployment candidates pending account, quota, and policy checks. | Select another stack; select deployment providers now. | Owner approved beginning local scaffolding. This does not approve live service connections, paid use, a source adapter, provider/model calls, scheduling, or external actions. Exact runtime pins are recorded in `18-deployment-and-operations.md` and can be revised before deployment. | `18`, `27` |

## Owner-confirmed updates (2026-12-02)

| ID | Decision or observation | Consequence |
| --- | --- | --- |
| U01 | Akash Anand confirmed OutPost is for him. | O01 resolved; use his name only with actual owner-provided facts. |
| U02 | `akashanand.office@gmail.com` is the intended sending address. | Sender preference in O03 resolved; account ownership, OAuth and send activation remain pending. |
| U03 | Internship leads must show an application path, role-relevant contact when evidenced, relative fit/chance-to-progress reasons and stipend information with honest unknowns. | Add `25-lead-ranking-and-compensation.md`; no fabricated probability or salary floor. |
| U04 | Later expansion should find B2C/B2B freelance clients through evidenced problems. | Scope a separate future Phase 5; no current auto-outreach. |
| U05 | Owner screenshot shows ₹12,150.00 JarvisLabs balance on 2026-12-02; expiry and balance type are not visible. | O08 remains open for exact account terms and usable credit; do not infer years of credit life. |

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
| O01 | **Resolved:** Akash Anand confirmed owner identity on 2026-12-02. Degree, skills and projects remain unverified separately. | No identity block; profile facts still needed |
| O02 | Main target confirmed as internships matching Akash’s actual role. Exact role names, geography, weekly hours, start/blackout dates, minimum acceptable stipend and email cap remain unknown. | Fit and drafting |
| O03 | Exact sender designated: `akashanand.office@gmail.com`. Verified skills/projects/links, account OAuth, outreach cap and blocklist still unknown. | Drafting/sending |
| O04 | Duplicate identity: same person plus same role/company within rolling 30 days? Specify canonical role/contact and whether referrals share the rule. | Phase 2 |
| O05 | What does owner confirmation of a guessed email mean, and may it be sent? Default P02 forbids unconfirmed guess. | Phase 2 |
| O06 | How should “not now” and “not interested” differ for future outreach? Default P03 stops automation; explicit opt-out is permanent. | Phase 2 |
| O07 | Confirm benchmark sample and quality threshold; 80% usable drafts at Phase 1 and 50%+ unedited approvals are distinct metrics. | Phase 0/1 |
| O08 | Screenshot shows ₹12,150.00 on 2026-12-02; expiry, grant vs purchased balance, available Token Factory usage, model IDs/rates, provider limits/terms and other free tiers still unverified. | Cloud activation |
| O09 | Exact external access and retention/deletion policy, recipient jurisdiction, privacy notice, and OAuth consent configuration: not specified. | Phase 2 |
| O10 | Whether “Instinct/Instantly” refers to a tool at all: unknown; no integration in MVP. | No MVP block |
| O11 | Exact internship target roles/skills, availability, location, start/blackout dates, stipend floor and weekly outreach cap are still needed. | Fit and real drafting |
| O12 | Freelance services, portfolio, B2C/B2B customer segments, permitted public sources and budget are unknown. | Future Phase 5 only |

No unanswered item should be converted into a guessed value. Evidence of a personal project may be stored internally; attaching “proof” to every email is not a requirement. A public work link is optional when relevant. The owner can approve the full written specification after these critical values are filled. See `23-source-traceability.md` for conflicts.
