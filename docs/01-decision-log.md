# Decision log and unresolved questions

Status: working specification, updated 2026-12-04. `Accepted from source` means the PDFs explicitly require it; it does **not** mean the owner has confirmed a personal fact or a live provider capability. Record accepted owner decisions, proposals, and open questions separately. A decision here does not mean its planned behavior has been implemented.

## Owner-confirmed architecture decision (2026-12-04)

| ID | Decision | Alternatives considered | Reason and consequence | Affected documents |
| --- | --- | --- | --- | --- |
| A01 | Use one deterministic, persisted pipeline orchestrator with bounded, typed AI workers for triage, research summarization, drafting, and quality critique. No open-ended agent planning or agent-to-agent delegation. Public source retrieval, filtering, deduplication, policy enforcement, state changes, budgets, approvals, and delivery remain code-owned. Run company research and contact research in parallel only after company identity is normalized; draft and QA remain dependency-gated. AI workers cannot approve or send. | Autonomous supervisor that plans/dispatches agents; free-form agent collaboration; fully sequential workers. | The workflow is auditable and resumable; only independent work is parallelized. The exact approval and no-invented-facts rules remain enforced outside model judgment. This is a design decision, not implementation status. | `15`, `14`, `16`–`19`, `24`; behavior references in `06`, `09`–`12`, `20` |

## Owner-confirmed Phase 1 implementation decision (2026-12-04)

| ID | Decision | Alternatives considered | Reason and consequence | Affected documents |
| --- | --- | --- | --- | --- |
| A03 | Implement the fixed pipeline as plain deterministic Python using `asyncio` and typed contracts; do not add LangChain or LangGraph for the current MVP. Keep persisted run/stage state in OutPost's own tables. Revisit only if workflow requirements become materially more dynamic. | LangGraph directly; LangChain plus LangGraph. | The current workflow is known and bounded, while OutPost already owns durable run/stage state. A framework checkpoint layer would duplicate persistence without a demonstrated need. This is an owner-approved implementation direction, not evidence that the runner exists. | `15`, `16`, `18`, `19`, `24`, `27`, `28` |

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

## Owner-accepted implementation decisions (2026-12-04)

The owner accepted P01–P07 and the O06/O07 resolutions on 2026-12-04. These decisions define policy; they do not mean the behavior is implemented.

| ID | Accepted decision | Alternatives not selected | Reason / phase | Affected docs |
| --- | --- | --- | --- | --- |
| P01 | Sending stays disabled until exact sender/recipient/content approval and the Gmail reconciliation contract are verified. | Enable sending before exact binding and unknown-send recovery are proven. | A Gmail timeout can leave an unknown send state; Phase 2. | `06`, `12`, `17`, `27` |
| P02 | A guessed address remains research-only until Akash confirms the exact address. Confirmation records `owner_confirmed_guess` provenance; it is not public verification and never replaces separate exact-message approval. | Treat address patterns as verified; or prohibit an owner-confirmed exact address from ever becoming send-eligible. | Resolves no-invented-address tension; Phases 1–2. | `10`, `11`, `12`, `27` |
| P03 | Any reply ends automated follow-up eligibility. A later check-in after “not now” is a new, separately reviewed and approved action. Explicit opt-outs are permanent. | Automatically schedule after a reply or “not now”; treat opt-out as an ordinary decline. | Resolves template conflict; Phase 2. O06 further defines role-level generic declines versus permanent person-level opt-outs. | `06`, `07`, `13`, `27` |
| P04 | Include separate immutable approval and delivery-attempt records in the initial schema. | Keep approval mutable on the draft or defer durable delivery attempts to Phase 2. | Supports exact authorization, audit and safe retry/reconciliation; Phase 1 schema. | `12`, `14`, `19`, `27` |
| P05 | Use 25 sourced jobs and require 25/25 schema-valid outputs, plus zero invented facts. Human usability scoring is separately defined under O07. | Use a larger 50-job sample with 49/50 valid outputs. | At a sample size of 25, 24/25 is only 96%; Phase 0. | `19`, `27` |
| P06 | Keep Gmail job-alert ingestion, replies, follow-ups and calendar in Phase 2. | Enable those mail/calendar features during Phase 1. | Phase 1 can work without mail/calendar permissions. | `05`, `06`, `13`, `24`, `27` |
| P07 | Use macOS Keychain for local secrets and platform secret stores when hosted; do not keep plaintext secrets in Git. | Plaintext repo/local key files or one shared secret store across environments. | Resolves local/hosted secret handling; Phase 0. | `17`, `18`, `27` |

| O06 | A generic “not interested” closes that role/contact thread and never triggers future automation. Only an explicit “do not contact” creates a permanent person-level block. Any later message is a new owner-reviewed action with exact approval. | Permanently suppress every generic decline; or leave a declined thread eligible for automated follow-up. | Keeps role-level declines scoped while honoring clear opt-outs; Phase 2. | `01`, `06`, `07`, `13`, `19`, `27` |
| O07 | A draft is usable only when every personal/company/job claim is supported, role and contact details are accurate, it contains no placeholders or unsupported numbers, and it is relevant, clear, and has a sensible call to action. Keep the 25/25 schema-valid and zero-invented-facts gates separate from Phase 1's ≥80% usable-draft target and 50%+ unedited-approval metric. | Count schema validity alone as usability; merge the separate quality and approval metrics. | Makes human scoring auditable without weakening factual gates; Phase 0 fixture and Phase 1 evaluation. | `01`, `19`, `24`, `27` |

## Owner decisions required before activation

| ID | Question / current value | Blocks |
| --- | --- | --- |
| O01 | **Resolved:** Akash Anand confirmed owner identity on 2026-12-02. Degree, skills and projects remain unverified separately. | No identity block; profile facts still needed |
| O02 | Main target confirmed as internships matching Akash’s actual role. Exact role names, geography, weekly hours, start/blackout dates, minimum acceptable stipend and email cap remain unknown. | Fit and drafting |
| O03 | Exact sender designated: `akashanand.office@gmail.com`. Verified skills/projects/links, account OAuth, outreach cap and blocklist still unknown. | Drafting/sending |
| O04 | **Resolved 2026-12-04:** block the same normalized role plus same recipient for a rolling 30 days, across source URLs and referrals. Role identity uses stable ATS/requisition ID when available, otherwise canonical application URL, otherwise normalized company domain + title + location; recipient identity uses normalized email. | Phase 2 implementation contract |
| O05 | **Resolved 2026-12-04:** exact owner confirmation can make a guessed address eligible for review/send with `owner_confirmed_guess` provenance; public-verification status must not be claimed, and exact-message approval is still required. | Phase 1 research labeling; Phase 2 send guard |
| O06 | **Resolved 2026-12-04:** any reply ends automated follow-ups; “not now” requires a new separately approved action; generic “not interested” closes that role/contact thread; explicit “do not contact” is a permanent person-level block. | Phase 2 |
| O07 | **Resolved 2026-12-04:** usability rubric accepted as above. The 25-job/25-valid-output/zero-invention Phase 0 gate remains distinct from Phase 1's ≥80% usable-draft target and 50%+ unedited-approval metric. | Phase 0 fixture and Phase 1 evaluation |
| O08 | Screenshot shows ₹12,150.00 on 2026-12-02; expiry, grant vs purchased balance, available Token Factory usage, model IDs/rates, provider limits/terms and other free tiers still unverified. | Cloud activation |
| O09 | Exact external access and retention/deletion policy, recipient jurisdiction, privacy notice, and OAuth consent configuration: not specified. | Phase 2 |
| O10 | Whether “Instinct/Instantly” refers to a tool at all: unknown; no integration in MVP. | No MVP block |
| O11 | Exact internship target roles/skills, availability, location, start/blackout dates, stipend floor and weekly outreach cap are still needed. | Fit and real drafting |
| O12 | Freelance services, portfolio, B2C/B2B customer segments, permitted public sources and budget are unknown. | Future Phase 5 only |

No unanswered item should be converted into a guessed value. Evidence of a personal project may be stored internally; attaching “proof” to every email is not a requirement. A public work link is optional when relevant. The owner can approve the full written specification after these critical values are filled. See `23-source-traceability.md` for conflicts.
