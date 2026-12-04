# OutPost master research prompt for open decisions

**Historical snapshot:** this prompt records the baseline questions submitted for research before the December 4, 2026 report was reviewed. It is retained for traceability; its framework recommendation and runtime statements are not current decisions. See `01-decision-log.md`, `18-deployment-and-operations.md`, and `28-phase-1-implementation-plan.md` for current outcomes.

Copy everything inside the prompt below into Google Deep Research. The prompt contains all project context and decision status required for the research.

---

## Prompt to paste into Google Deep Research

You are a senior product architect, technical researcher, privacy/security reviewer, and implementation planner. Conduct current, source-backed research to help finalize the remaining decisions for **OutPost**, a personal internship discovery and review assistant for Akash Anand.

Do not implement code, edit documents, create accounts, connect services, install packages, invoke OutPost source/provider APIs, inspect private account data, spend money/credits, contact anyone, or enable external actions. Use web research on public sources only. Your job is research, analysis, and recommendations.

## Complete project context

### Product goal

OutPost should help one owner discover internship opportunities, research roles and companies using public evidence, prepare truthful outreach drafts, and review opportunities in a private owner-only queue. The first useful version ends at human review. It is not a bulk outreach tool, auto-application bot, or autonomous multi-agent system.

The intended owner is Akash Anand. Akash’s degree details, current year, skills, projects, experience, public links, internship preferences, availability, stipend preference, and blocklist have not been independently verified. Never guess these personal facts. Leave unknown fields explicitly unknown and identify which answers must come from Akash.

The intended sender address is `akashanand.office@gmail.com`, but account ownership, OAuth authorization, and permission to use it have not been verified. Do not ask for passwords, API keys, OAuth tokens, private inbox exports, or payment credentials.

An owner screenshot showed a JarvisLabs balance of ₹12,150.00 on 2026-12-02. The type of balance, eligible products, expiry, restrictions, and whether it can be used for model/API inference are unknown. Treat it only as a clue. It is not verified AI credit.

### Approved direction and implementation status

- Local preparation stack: Next.js owner interface, Python runner, Supabase database/auth. This approves local scaffolding only. No hosted Supabase, Vercel, GitHub Actions, Gmail, Calendar, job source, or AI provider account is connected or approved for live use.
- Target runtimes: Node.js `26.13.0` and Python `3.14.10`. The current execution shell has reported Node `26.7.0`, even though the project target is `26.13.0`. Python `3.14.10` was resolved with uv. Docker CLI is present in the current environment, but its engine was not running when checked.
- The web starter has Next.js and React package pins with an npm lockfile. The Python runner has a dependency-free `pyproject.toml` and uv lockfile. There is no implemented OutPost feature behavior yet.
- Phase 1 can start locally with synthetic fixtures and fake providers while Phase 0 research continues. Real public-source ingestion, real model calls, and scheduled polling remain gated by evidence and owner review. Sending is unavailable throughout Phase 1.
- Current engineering recommendation: use LangGraph directly for the fixed workflow; do not add the LangChain umbrella package unless a concrete integration needs it. This framework choice is a recommendation, not yet formally accepted by the owner.
- Current Phase 1 design proposal: one fixed, deterministic graph; bounded typed workers; JSON Schema contracts shared by Python and TypeScript; Pydantic in Python; a TypeScript JSON Schema validator; application-owned run/stage records as business-state truth; optional LangGraph Postgres checkpointing only for graph execution recovery. This is a proposal to examine, not an accepted final implementation choice.

### Settled policy — preserve these decisions

These rules have already been accepted. Do not reopen them unless reliable current evidence exposes a material contradiction; if so, explain the conflict and leave the accepted rule unchanged pending an owner decision.

- **P01:** Sending stays disabled until exact sender, recipient, and content approval are bound to a verified delivery/reconciliation process. Phase 1 has no send credential, send route, or send button.
- **P02:** A guessed email is research-only until Akash confirms that exact address. Record provenance as `owner_confirmed_guess`; never call it publicly verified. Exact message approval remains separately mandatory.
- **P03:** Any reply ends automated follow-up eligibility. “Not now” requires a new separately reviewed and approved action. Explicit opt-outs are permanent.
- **P04:** The initial schema must have separate immutable approval and delivery-attempt records even though actual delivery is Phase 2.
- **P05:** Phase 0 evaluation uses 25 sourced jobs and requires 25/25 schema-valid outputs and zero invented facts. Do not weaken this to an average percentage.
- **P06:** Gmail job-alert ingestion, replies, follow-ups, and Calendar remain Phase 2.
- **P07:** Use macOS Keychain for local secrets and platform secret stores when hosted. Never commit plaintext secrets.
- **O04:** Duplicate prevention blocks the same normalized role plus same recipient for a rolling 30 days, including referrals and alternate source URLs. Prefer stable ATS/requisition ID for role identity; otherwise canonical application URL; otherwise normalized company domain + title + location. Normalize recipient email.
- **O05:** Exact owner-confirmed guessed addresses may be considered under `owner_confirmed_guess` provenance; they remain distinct from publicly verified addresses and require exact-message approval.
- **O06:** Any reply ends automated follow-up. A generic “not interested” closes that role/contact thread and does not trigger future automation. Only explicit “do not contact” permanently blocks the person. Any later outreach action must be separately reviewed and exactly approved.
- **O07:** A draft is usable only if every personal/company/job claim is supported, role and contact details are accurate, it has no placeholders or unsupported numbers, and it is relevant, clear, and has a sensible call to action. Keep this human usability score separate from 25/25 schema validity and zero invented facts. The later Phase 1 targets of at least 80% usable drafts and at least 50% approved without edits are distinct metrics.

### Non-negotiable product constraints

- Public sources only. No login scraping, CAPTCHA bypass, social-network automation, bulk messaging, or automatic application submission.
- Code, not an AI worker, owns source access, filters, deduplication, provenance validation, policy, budgets, persistence, approvals, and delivery.
- Use one deterministic persisted orchestrator with bounded, typed worker proposals. No open-ended supervisor planning, generated graph plans, free-form agent collaboration, or agent-to-agent delegation.
- Company and contact research may run concurrently only after company identity is normalized. Downstream stages must wait for required results, including explicit empty or failed outcomes.
- AI workers cannot approve, send, apply, change blocklists, alter spending limits, mutate policy, or edit audit history.
- Every claim about the owner, role, company, or contact must be supported by evidence. Unknown values stay unknown. External pages and model output are untrusted input.
- No cash spend, unapproved paid fallback, automatic provider switch, or use beyond a verified cap. A free tier or promotional balance is not assumed to be available or permanent.
- Phase 1 ends at a review-only queue. A later Phase 1 read-only poll may be considered only after the Phase 0 gate, end-to-end evidence, manual-pilot review, and explicit owner-controlled feature activation. It must never send mail or create Calendar events.

### Unresolved decisions and facts

Use the IDs below to organize the report. A research recommendation cannot substitute for an owner’s personal answer or account evidence.

- **O02 — Internship preferences:** target role titles/job families, seniority, geography, remote/hybrid preference, weekly hours, start date and blackout dates, stipend preference/floor, and acceptable opportunity/outreach cap are not known.
- **O03 — Owner facts and sender:** owner-verified education, skills, projects and links; exact sender-account ownership; OAuth consent; outreach cap; and blocked companies/domains/people remain unknown. The address itself is designated, but account control is not verified.
- **O08 — Provider and credit evidence:** exact AI provider/model, API eligibility, account credit type, usable balance, expiry, rates, quotas, data terms, and no-cash route remain unverified. The JarvisLabs screenshot is not sufficient evidence.
- **O09 — Privacy and external access:** data retention/deletion/export, recipient jurisdiction, privacy notice, provider data handling, OAuth consent scopes, and external access boundaries are not decided.
- **O10 — “Instinct/Instantly”:** it is unclear whether this names a real desired tool. It is not an MVP blocker; likely defer unless the research finds an immediate dependency.
- **O11 — Internship profile/preferences:** repeats the missing target roles, skills, availability, geography, dates, stipend floor, and weekly cap. Consolidate with O02 rather than creating duplicate questions.
- **O12 — Future freelance expansion:** services, portfolio, customer segments, public evidence sources, and budget are unknown. This is explicitly deferred to a future phase; do not let it expand the internship MVP.
- **P0.3 — Public source:** Greenhouse is a candidate only. No first job source is selected. Current terms, lawful/public access path, endpoint behavior, coverage, limits, attribution, and direct application-link quality need research.
- **P0.3/P0.6 — Model route:** no model/provider route or fallback is selected. Exact account, terms, structured-output support, live cost, available credits, expiry, data handling, and benchmark cap need evidence. A planning ceiling of ₹50 in provider test credits appears in the proposed evaluation plan; verify whether it means credit-only usage and do not authorize cash spending.
- **P0.3/P0.4 — Hosting and CI:** Supabase, Vercel, and GitHub Actions are candidates only. Public plan pages do not verify account eligibility, actual quota remaining, billing controls, region, or backup settings.
- **P0.4 — Environment:** Node in the execution shell is below the project pin. Docker CLI is installed but no running Docker-compatible engine was confirmed. Hosted environment separation, CI wiring, secret stores, migration rehearsal, and recovery evidence remain incomplete.
- **Phase 1 — Framework:** compare plain deterministic Python, LangGraph directly, and LangChain plus LangGraph. LangGraph is currently recommended but not owner-approved. Determine whether its durable checkpoint feature adds value beyond OutPost’s own run/stage records.
- **Phase 1 — Data access security:** settle how the authenticated Next.js owner session and Python runner use Supabase/Postgres under owner-scoped row-level security, without placing a service-role secret in the browser or giving secrets to AI workers. If no current supported safe pattern is demonstrated, mark this as a design blocker.
- **P0.5 — Evaluation fixture:** no public source or owner profile is selected, so the 25-job fixture is not built. The accepted quality gates and usability rubric are defined above; source selection and representative roles remain open.

## Research tasks

### 1. Owner-only facts and questions

Separate what can be researched from what Akash must answer. Build the smallest owner questionnaire needed for the next safe step. Group questions about:

- Verified education, skills, projects, links, and evidence for each factual claim.
- Role types, seniority, locations, work mode, hours, start/blackout dates, stipend preferences, weekly cap, and blocklist.
- Confirmation of control of the designated Gmail account and whether he may later authorize limited OAuth access. Do not ask for a password, token, or inbox dump.
- Whether “Instinct/Instantly” should remain deferred.

Mark every field `owner input required`, `externally verifiable`, `already confirmed`, or `deferred`. Do not infer personal details from public search results, screenshots, or illustrative examples.

### 2. Public job-source comparison

Compare a short list of viable first sources for read-only internship discovery. Include Greenhouse and other providers only where official sources establish a public or explicitly permitted access path. For each, investigate:

- Official API/endpoint and authentication requirements; whether login or CAPTCHA bypass would be required.
- Terms, attribution, rate limits, pagination, freshness, service stability, and maintenance burden.
- Evidence-backed coverage of internship/student/new-grad roles and geographies. Do not infer broad coverage from a few company boards.
- Availability and reliability of employer, title, description, location, posted/updated dates, compensation, stable requisition ID, canonical job URL, and direct apply URL.
- Whether the direct application link can be rechecked and confirmed to be the same role; correct behavior when only a general careers page exists.
- A fair sample method to use after Akash supplies target preferences.

Recommend one first adapter and one fallback only if supported by evidence; otherwise recommend postponing source selection. List clear disqualifiers. Do not make live calls or treat public API docs as proof of account approval.

### 3. AI provider, account credits, and benchmark

Compare no more than three suitable provider/model routes for bounded classification, evidence summarization, and draft generation with structured JSON. Use current official documentation, release notes, pricing, terms, privacy/security sources, and package metadata. For each route report:

- Exact current model/product identifier, availability, API endpoint, structured schema support and limitations, input/output limits, rate limits, and known latency constraints.
- Input/output price, currency, caching/tool charges, free trial or promotional-credit eligibility, expiry, exclusions, account requirements, and whether a payment method or cash bill could be triggered.
- Data retention/training controls, processing region/jurisdiction, and which settings must be checked in Akash’s account.
- Python 3.14.10 and current dependency compatibility, citing current package/release evidence.
- A minimal benchmark plan and conservative token/cost estimate under a verified credit-only cap. Require 25/25 valid JSON outputs and zero invented facts; score O07 usability separately. Include a stop condition and no automatic fallback.

Research JarvisLabs’ official credit terms to determine whether this balance can apply to model inference/API calls, hosted compute only, or another product. Do not infer from the ₹12,150.00 screenshot. State the exact dashboard evidence Akash must check: balance classification, eligible product, expiry, region, restrictions, billing/payment setup, and available model/API route. Public research cannot verify account-specific balance.

Do not place provider calls, spend credits, or recommend a route as active until account-specific evidence is supplied.

### 4. Hosting, database, auth, CI, and local runtime

Evaluate Supabase, Vercel, and GitHub Actions as candidates only. Use current official docs, terms, pricing and release information. For each cover:

- Plan eligibility, quotas, overage/billing behavior, payment controls, region, project pause behavior, database storage/egress, backup/PITR/restore, auth capability, build/runtime limits, scheduled-job suitability, and CI minutes.
- Which facts are public plan limits versus owner-account settings or remaining quotas.
- Safe local/test/production separation, migration promotion/recovery, and evidence required before hosted selection.
- Supabase CLI and local container requirements; distinguish installed Docker CLI from an active Docker-compatible engine.
- Compatibility of current Node/Python pins with Next.js, Supabase tooling, LangGraph candidates, and selected libraries. Distinguish project pin from vendor minimum version.
- What can safely be built locally without hosted accounts, credentials, or billing.

Do not link an account, configure billing, deploy, run hosted migrations, or alter account settings.

### 5. Orchestration choice: plain Python vs LangGraph vs both

Compare (1) a plain deterministic Python state machine/orchestrator, (2) LangGraph used directly, and (3) LangChain plus LangGraph for this exact fixed workflow. Evaluate:

- Python 3.14 compatibility and supported versions; package dependencies, license, release stability and maintenance.
- Fixed dependency enforcement, resumability, bounded retry behavior, parallel independent work, observability, testability, and ease of auditing.
- Typed state/contracts, persistence/checkpoints, operational complexity, migration/lock-in costs, and whether any required capability cannot be implemented simply in plain Python.
- Whether framework checkpoint persistence duplicates or conflicts with application-owned run/stage records, how checkpoint tables are migrated, and current serialization/deserialization security guidance.
- Which provider-specific integration package is needed only after choosing a model.

Follow the accepted architecture constraints: no generated plans, autonomous graph changes, open-ended agents, or agent-to-agent delegation. Recommend the smallest adequate choice and say plainly whether `langchain` should be installed. Treat direct LangGraph as a current recommendation, not an approved decision.

### 6. Phase 1 database-access and auth boundary

Research supported Supabase patterns for the Next.js server-side owner session and Python runner. Compare practical least-privilege designs for manual run requests and persisted pipeline state. Explain:

- How server-side Next.js verifies the owner session and performs protected reads/writes.
- How the internal runner authenticates a request and associates it with the right owner.
- How row-level security remains effective and how the design prevents a service-role secret from reaching the browser, logs, prompts, or AI workers.
- Trust boundaries, secret placement, token lifetime/rotation, internal endpoint exposure, and negative access tests.
- Whether the design is acceptable for a single-owner manual Phase 1 runner and what must change before scheduling.

Use official Supabase and framework security documentation. If there is no well-supported safe design, identify this as a blocker; do not invent a security guarantee.

### 7. Privacy, retention, and legal questions

Map the data categories needed for MVP: owner profile facts, job descriptions/evidence, contact names/roles/emails, drafts, review decisions, provider inputs/outputs, usage, and audit events. Research current official platform/provider retention and security terms, and identify broadly applicable privacy questions for processing owner and public professional contact data. Avoid unsupported legal conclusions; mark legal points requiring qualified review.

Recommend data minimization and a proposed retention/export/deletion matrix. Include OAuth purpose and least-privilege scopes, privacy notice contents, recipient/provider jurisdiction checks, source-site terms, and handling of contact opt-outs. Do not collect or reproduce real contact details in the report.

### 8. Phase 0 and Phase 1 sequencing

Separate tasks that can proceed now with local synthetic data from tasks blocked on Akash’s profile, source research, provider/account evidence, or privacy decisions.

For Phase 0 packages, specify completion evidence and dependencies:

- **P0.1 Owner/scope:** owner facts, internship preferences, sender ownership, cap and blocklist.
- **P0.2 Policy:** P01–P07 and O04–O07 are already accepted; do not ask again.
- **P0.3 Source/provider audit:** selected public source, API terms, provider/model route, hosted/free quota and account evidence.
- **P0.4 Environment:** runtime alignment, local/test/prod separation, secrets, CI, migration and recovery evidence.
- **P0.5 Fixture:** 25 sourced representative jobs, immutable IDs, provenance, expected cases and O07 human scoring rubric.
- **P0.6 Benchmark:** verified route, credit-only cap, 25/25 schema validity, zero inventions, cost/usage reconciliation.

For Phase 1, recommend a gated implementation sequence:

1. Runtime and local database setup.
2. Owner-scoped schema/migrations and synthetic seed data, including immutable approval/delivery records without implementing delivery.
3. Shared JSON Schema contracts, Python validation, TypeScript validation, and fake source/model adapters.
4. Fixed deterministic orchestrator and budget shell with bounded retries, stage persistence, and resume behavior.
5. Owner-only review UI, evidence view, edits/reject/defer, and manual application tracking.
6. One verified read-only source adapter and deterministic filters once P0.3/P0.5 are complete.
7. Bounded research, contact evidence, truthful draft generation, and deterministic QA once owner facts and provider gates are complete.
8. End-to-end review-only evidence, then an explicitly reviewed read-only pilot. No send, mail, calendar, or auto-application capability.

For every step give prerequisites, deliverable, acceptance evidence, likely failure modes, and whether it can be implemented with fake data now.

## Research quality and safety rules

- State the research date and verify time-sensitive facts as of that date.
- Prefer primary/authoritative sources: official API documentation, terms, pricing, release notes, package metadata, privacy/security pages, and owner-visible account evidence. Secondary sources may identify questions but cannot alone support technical, pricing, legal, privacy, or policy conclusions.
- Cite every material claim with a clickable URL, page title, publication/update date if available, and the claim it supports. Never fabricate sources or claim access to an owner account.
- Separate verified fact, inference, recommendation, owner decision, and unknown. Label inferences explicitly and show the evidence.
- Show currency, region, tax, credit type, quota, expiry, and whether billing is cash or promotional credit. Do not treat free tiers as guaranteed or permanent.
- Do not ask for secrets or private inbox content. Do not invoke product/provider APIs or make live job-feed requests; no installations, account linking, deployments, payment setup, code/doc edits, or outbound actions.
- If official sources conflict, describe the conflict and identify which source is more current/authoritative. Leave unresolved conflict visible.
- Do not present a recommendation as accepted until Akash explicitly accepts it.

## Required report structure

1. **Executive summary:** what is decided, what remains, and what can safely proceed.
2. **Decision register:** table with ID, question, status (`accepted`, `researchable`, `owner input required`, `deferred`, or `blocked`), affected phase, consequence of leaving open, recommended next action, evidence needed, and whether research alone can close it.
3. **Evidence-backed comparison tables:** public job-source candidates; AI/provider candidates; hosting/database/CI candidates; orchestration candidates; database/auth patterns. Include source citations, limits, price/quota, account checks, and fit to OutPost constraints.
4. **Recommendations:** numbered recommendations for researchable decisions, alternatives considered, reasoning, implementation impact, and confidence. Keep owner-only decisions separate.
5. **Owner questionnaire:** minimal grouped questions Akash must answer, with “unknown / decide later” where acceptable. Do not repeat accepted rules.
6. **Phase 0 completion plan:** ordered tasks, dependencies, required evidence, blockers, and tasks that can continue in local/fake mode.
7. **Phase 1 decision and package plan:** recommended architecture, runtime compatibility, packages to add later, packages not to install now, data/auth boundary, migration/checkpoint plan, CI checks, and fake-to-live gates.
8. **Privacy/retention proposal:** data categories, minimal retention, deletion/export, owner notice, contact opt-out handling, and points requiring qualified legal review.
9. **Risk register:** likelihood/impact, signal, mitigation, responsible party, and gate. Include source coverage drift, inaccurate claims, provider quota/outage, credit misunderstanding, RLS bypass, secret exposure, and unsafe activation.
10. **Unresolved decisions:** every open item and why it cannot be closed by public research alone when owner input/account evidence is needed.
11. **Three next actions:** in exact order. State whether anything needs to be installed now. Default to no AI/provider package or hosted integration until its gate passes; name local infrastructure prerequisites only if missing.

Be concrete and specific to this project. Avoid generic “use multiple AI agents” advice. Do not claim Phase 0 or Phase 1 is complete. Do not fill unknown values just to make the decision register look finished. Prefer a small viable implementation and explicit deferrals over speculative integrations.

---
