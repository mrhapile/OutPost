# OutPost implementation checklist

**Status:** Phase 0 has started. The Next.js starter scaffold exists, but no OutPost product behavior is implemented. Public documentation checks are recorded in `18-deployment-and-operations.md`; account-specific checks and owner decisions remain blocked. This document operationalizes `24-phase-by-phase-build-plan.md`; detailed Phase 1 sequence and package prerequisites are in `28-phase-1-implementation-plan.md`. Architecture decision A01 in `01-decision-log.md` and the worker contracts in `15-api-and-job-contracts.md` govern every phase.

## Phase 0 execution ledger

Updated 2026-12-04. A checkbox below is marked only when its stated evidence exists. “In progress” is not completion evidence.

| Package | Status | Current evidence / blocker | Next action |
| --- | --- | --- | --- |
| P0.1 Owner and scope | In progress | User confirmed Akash Anand remains the intended project owner. His role preferences, profile facts, availability, stipend preference, outreach cap, and blocklist still need confirmation; sender account ownership remains unverified. | Collect owner-specific profile/preferences and verify the designated sender account owner separately. |
| P0.2 Critical policy | Verified | Owner accepted P01–P07 and resolved O04–O07, including generic-decline scope and the human usability rubric. | Carry these decisions into fixture cases, contracts, and implementation; reopen only by explicit owner change. |
| P0.3 Source/provider audit | In progress | Research review is recorded in `18-deployment-and-operations.md`. Ashby and Greenhouse remain watchlist candidates pending target roles, geographies, and employer coverage; JarvisLabs remains unverified at account level. Public plan/provider documentation is not account-specific evidence. | Confirm target scope and source choice; inspect intended provider/service dashboards; record terms, quotas, balance/expiry, billing controls, and approved model/cost evidence. |
| P0.4 Repo/environment | In progress | A02 records owner approval for local stack; A03 selects plain Python. Next.js/npm and Python/uv lockfiles exist; Python `3.14.10` resolves in the runner. `.nvmrc` is updated to Node `26.13.1`; user reported `26.13.0` and this execution shell previously reported `26.7.0`. Docker CLI was present but its engine was not running when checked. No hosted environments, CI, or migrations have been configured. | Align Node to `26.13.1`; start a Docker-compatible runtime; verify local Supabase start/status and clean local setup. Configure CI only after account quota review; rehearse migration procedure on disposable data. |
| P0.5 Evaluation fixture | Blocked | The owner accepted 25 sourced jobs, 25/25 schema-valid outputs, zero invented facts, and the O07 human usability rubric. No source or target profile is selected. | After P0.1/P0.3, select sourced roles and version immutable fixtures with the accepted rubric. |
| P0.6 Provider benchmark | Blocked | No route, model, account balance/expiry, budget reservation, or benchmark fixture is verified. No provider calls made. | After P0.3/P0.5, confirm the no-cash cap and run bounded tests only on an approved route. |

No external outreach, scheduling, or paid provider call has occurred. The generated Next.js starter is scaffolding only; it does not implement OutPost behavior.

## How to use this checklist

- Work in phase/package order. Do not mark an item complete until its listed evidence exists.
- Track each package as `blocked`, `ready`, `in progress`, or `verified` in the task board. Record owner, decision IDs, PR/commit, and evidence link.
- Keep implementation and external integrations separate: completing a local mock flow does not prove provider access, scheduled operation, or live sending.
- Do not put real secrets, private inbox content, or unverified profile claims in source control or fixtures.
- Update the canonical spec and this checklist together when behavior changes. Record accepted decisions in `01-decision-log.md`.

## Always-on constraints

- [ ] One deterministic, persisted Python orchestrator controls the fixed workflow and stage transitions; `pipeline_runs` and `stage_executions` are its durable progress state.
- [ ] AI workers receive bounded typed inputs and return typed proposals; no open-ended planning, free-form worker chat, or direct worker-to-worker delegation.
- [ ] Code owns source access, filtering, deduplication, evidence validation, policy, budgets, persistence, approval, and delivery.
- [ ] Only normalized-company research and contact research may run concurrently; downstream work waits for committed dependencies.
- [ ] No model can approve, send, apply, alter a blocklist, edit audit history, or change spending limits.
- [ ] Every outbound action requires owner approval of the exact recipient and content; edits invalidate prior approval.
- [ ] Unknown facts stay unknown; every claim about the student, role, company, or contact is verified and source-linked.
- [ ] External pages, job posts, provider output, and messages are untrusted data.
- [ ] No login scraping, CAPTCHA bypass, social automation, bulk messaging, or automatic application submission.
- [ ] No cash charges, unapproved paid fallback, or provider use beyond the verified cap.
- [ ] Sending remains unavailable throughout Phase 1.

## Phase 0 — validate and prepare

**Exit condition:** required owner values are recorded, relevant decisions are resolved, source/provider terms and costs are verified, the evaluation fixture is ready, and the documentation gate is explicitly reviewed. No outreach occurs in this phase.

### P0.1 — Owner facts and scope

- [x] Confirm the project owner from `01-decision-log.md` (Akash Anand).
- [ ] Verify the intended sender account owner separately from the designated sender address and OAuth status.
- [ ] Verify degree, year, skills, projects, public links, and factual bases; mark missing facts as unknown.
- [ ] Record target internship roles, location/remote preference, weekly hours, start date, blackout dates, stipend preference, weekly outreach cap, and blocklist.
- [ ] Verify sender address designation separately from Gmail account ownership and OAuth status.
- [ ] Ensure PDF examples and illustrative names are not used as owner facts.
- [ ] Update `03-profile-facts-and-preferences.md` and resolve applicable O02/O03/O11 items.

**Evidence:** dated profile/preferences review with verified facts or explicit unknowns; no unsupported claim is available for drafting.

### P0.2 — Critical policy decisions

- [x] Record owner acceptance of P01–P07 in `01-decision-log.md`.
- [x] Resolve O04: same normalized role and recipient within a rolling 30 days, including across referrals.
- [x] Resolve O05: exact owner-confirmed guessed address may be reviewed with `owner_confirmed_guess` provenance; it is not public verification and still needs exact-message approval.
- [x] Resolve O06: generic “not interested” closes the role/contact thread; only explicit “do not contact” permanently suppresses the person.
- [x] Resolve O07: approve the usability rubric; keep 25/25 valid outputs and zero inventions distinct from later usability/unedited-approval metrics.
- [x] Include separate approval and delivery-attempt records in the initial schema (P04).
- [x] Confirm Phase 1/2 boundaries and secret storage approach (P06/P07).
- Do not revise R01–R09 without an explicit owner decision and updated negative cases.

**Evidence:** decision log contains each decision, alternatives, date, affected documents, and owner; no decision is inferred from a source PDF.

### P0.3 — Source and provider verification

- [ ] Pick one public job source for the first adapter; verify its current API/access path, terms, rate limit, and required attribution.
- [ ] Verify a direct application link can be obtained and rechecked for the same role.
- [ ] Verify selected AI provider/model IDs, structured-output support, input/output limits, rates, currency, data handling, quotas, and fallback eligibility.
- [ ] Verify the account balance type, expiry, and usable credits from the account itself; do not rely on a screenshot amount alone.
- [ ] Verify Supabase, Vercel, and scheduled-runner quotas and region assumptions in the intended accounts.
- [ ] Record evidence URLs, date checked, limitations, and recheck date in a provider/source matrix.
- [ ] Confirm no payment method or automatic paid fallback is enabled.
- [ ] Keep Gmail send credentials and Calendar event-write permissions disconnected.

**Evidence:** dated provider/source matrix with account-specific evidence and a verified hard cap. Any unverified provider remains disabled.

### P0.4 — Repository and environment

- [x] Confirm the stack and package layout against `18-deployment-and-operations.md`; record exact runtime versions.
- [x] Document local, CI/test, and production environment separation; actual environments still need setup.
- [x] Document keychain/local-secret and hosted-secret procedures; verify secret hygiene during setup.
- [x] Select npm `package-lock.json` for `apps/web/` and uv `uv.lock` for `runner/`.
- [x] Specify proposed CI checks and prohibit billable provider calls; hosted runner/quota selection remains pending.
- [x] Define migration naming, forward-fix/restore recovery, and disposable local/test database approach; execution evidence remains pending.
- [x] Create the initial project skeleton only after the stack is decided.
- [x] Keep the scheduler, Gmail send, calendar-write, and paid-provider features disabled by default in the local environment template.

**Suggested locations, subject to P0.4 confirmation:**

| Path | Responsibility |
| --- | --- |
| `apps/web/` | Next.js owner review interface |
| `runner/` | Python orchestrator, source adapters, and bounded workers |
| `supabase/migrations/` | Versioned schema and row-level security policies |
| `contracts/` | Versioned JSON worker and API contracts |
| `fixtures/` | Synthetic or public, source-attributed evaluation records |

**Evidence:** clean local setup with aligned runtimes, locked dependencies, environment instructions, no committed secrets, and migration/recovery procedure exercised on disposable data.

### P0.5 — Evaluation fixture and rubric

- [ ] Select 25 representative public opportunities, or choose a larger sample that makes the 98% threshold measurable.
- [ ] Include seniority exceptions, ambiguous role requirements, location/remote constraints, missing dates, missing compensation, weak contact evidence, and prompt-injection content.
- [ ] Store source URL, retrieval date, expected result, and a stable fixture ID for every item.
- [ ] Define the human scoring rubric for triage, research facts, contact validity, and draft usability.
- [ ] Define typed output schemas and invalid-output handling before provider calls.
- [ ] Ensure fixture records contain no private data or real credentials.

**Evidence:** immutable, versioned fixture set and rubric; sample size and threshold recorded in O07.

### P0.6 — Bounded provider benchmark

- [ ] Reserve the approved test budget before calling a provider.
- [ ] Run smoke calls only for verified routes; record model/version, schema validity, tokens, cost, and latency.
- [ ] Evaluate the fixture against the agreed threshold.
- [ ] Manually inspect every unsupported fact, contact, number, or source reference.
- [ ] Verify no paid fallback, cash charge, or spend-cap overrun occurred.
- [ ] Disable a route and record a blocker if any gate fails; do not silently weaken the rubric.

**Evidence:** reproducible benchmark report and reconciled usage ledger. Phase 0 exit remains blocked until required evidence and owner review are complete.

## Phase 1 — core discovery and review MVP

**Exit condition:** one real public job can move through the pipeline into an owner-only review queue with evidence and a truthful draft. No Gmail send path or credentials exist.

### P1.1 — Database foundation

- [ ] Create the minimum schema for owner/profile facts, sources/evidence snapshots, companies, opportunities, contacts, drafts, audit, usage, `pipeline_runs`, and `stage_executions`.
- [ ] Implement required separate approval/delivery entities per accepted P04; do not improvise their semantics in code.
- [ ] Add foreign keys, unique source identities, input digests, immutable fact/draft versions, and required indexes.
- [ ] Add owner-scoped row-level security to all owner data.
- [ ] Add migration rollback notes and disposable data seeding.
- [ ] Store only necessary evidence text; redact secrets and minimize prompt content in logs.

**Evidence:** schema matches `14-data-model.md`; migrations and access policies are reviewed before the runner uses the database.

### P1.2 — Deterministic orchestrator

- [ ] Implement the fixed, versioned Python workflow from `15-api-and-job-contracts.md` in a manual-run mode.
- [ ] Validate dependencies in code; reject an out-of-order or unknown stage.
- [ ] Persist a run ID, workflow version, stage key/version, input digest, attempt, status, timestamps, and output reference.
- [ ] Checkpoint each completed stage and resume from committed output after a later stage fails.
- [ ] Add a database lease to prevent overlapping runs.
- [ ] Keep source fetching, filters, policies, budget, state transitions, and delivery in code.
- [ ] Use fake AI workers first; prove stage dependencies without provider credentials.
- [ ] Ensure stage failures remain isolated and mark dependent work blocked/partial.

**Evidence:** local manual run demonstrates dependency enforcement, independent checkpoint recovery, and no unauthorized worker capabilities.

### P1.3 — Budget and model router

- [ ] Implement preflight reservation and owner cap enforcement before any model call.
- [ ] Use only verified provider/model routes and structured-output contracts.
- [ ] Bound input/output tokens, timeout, retries, and any repair retry.
- [ ] Record estimated and reconciled cost, model, stage, and run in the ledger.
- [ ] Stop safely at cap or provider failure; never route to an unverified paid fallback.
- [ ] Leave malformed/uncertain results quarantined or `needs_human`.

**Evidence:** cap/provider-failure scenarios prevent further calls and preserve resumable state.

### P1.4 — One public source adapter

- [ ] Implement one verified public board/feed adapter only.
- [ ] Capture original URL, canonical URL, external ID, retrieved time, title, company, location, requirements, date, compensation, and direct apply path where available.
- [ ] Sanitize and length-limit external text; reject unsafe URL schemes and prohibited/private paths.
- [ ] Normalize identity and deduplicate without merging distinct roles.
- [ ] Label missing dates/compensation/contact data honestly.
- [ ] Add source health, bounded pagination, rate handling, and failure recording.

**Evidence:** source fixture produces a provenance-complete normalized record; duplicate and malformed inputs are handled safely.

### P1.5 — Deterministic prefilter and fit triage

- [ ] Apply the seniority/experience hard filter in code before the AI call.
- [ ] Apply only confirmed location, hours, dates, and stipend preferences.
- [ ] Call the fit worker with the minimum opportunity and preference snapshot.
- [ ] Require a typed 1–5 score, reasons, uncertainty, and cited job spans.
- [ ] Keep score 3 visible without auto-drafting; hide 1–2 with a recorded reason; allow 4–5 to proceed only if required evidence exists.
- [ ] Display relative fit tiers, never invented acceptance probabilities.

**Evidence:** benchmark results meet the agreed rubric; unknown preferences do not become positive matches.

### P1.6 — Company and contact research

- [ ] Resolve canonical company identity before starting either research stage.
- [ ] Retrieve public company and contact evidence through code-owned allowlisted sources.
- [ ] Run company research and contact research concurrently only with immutable normalized-company inputs.
- [ ] Persist each stage result independently, including valid empty contact results.
- [ ] Require every company fact and contact role/email to cite evidence snapshot IDs, URLs, and retrieval dates.
- [ ] Keep guesses distinct from public verification; an exact owner-confirmed address uses `owner_confirmed_guess` provenance per accepted P02/O05.
- [ ] Cache company evidence for at most 30 days and refresh earlier when facts are stale or role-critical.

**Evidence:** two opportunities at one company reuse valid cached facts; empty/failed research does not invent or erase results.

### P1.7 — Draft generation and quality checks

- [ ] Build draft inputs from current verified profile fact versions and source-linked opportunity/company/contact evidence only.
- [ ] Produce a draft proposal with fact/evidence IDs and unresolved fields; never send from the worker.
- [ ] Enforce subject/body length, placeholders, allowed numbers, exact URLs, recipient provenance, and content digest in code.
- [ ] Run the semantic critic only as a bounded quality signal; it cannot override a code failure or approve.
- [ ] Attempt no more than two revisions; move unresolved output to `needs_human`.
- [ ] Invalidate QA when referenced facts go stale or the owner edits the draft.
- [ ] Permit review-only notes where contact information is missing; never mark those send-ready.

**Evidence:** fabricated, stale, unsupported, or malformed draft claims are blocked; only code-validated drafts enter the review queue.

### P1.8 — Owner review UI

- [ ] Require authenticated owner access and verify row-level data scoping.
- [ ] Show opportunity source, retrieval date, application link/path type, stipend status, fit reasons, evidence, and uncertainty.
- [ ] Show exact sender, recipient/address provenance, subject, body, cited profile/company facts, QA verdict, and cost before review.
- [ ] Support edit, reject, defer, and review-only approval intent; edits create a new version and rerun QA.
- [ ] Show stage/run progress as informational; never imply a worker’s success is owner approval or delivery.
- [ ] Ensure keyboard, screen-reader, mobile, empty, stale, and error states are usable.
- [ ] Confirm there is no Gmail send scope, send button, or delivery endpoint enabled in Phase 1.

**Evidence:** owner can review, edit, reject, and trace every claim to evidence without any send capability.

### P1.9 — Manual pilot, then scheduling

- [ ] Run the complete flow manually against the evaluation set.
- [ ] Fix blockers and repeat affected acceptance cases.
- [ ] Collect the defined usability sample and report denominators, failure types, source coverage, and costs.
- [ ] Enable scheduled read-only polling only after Phase 1 exit criteria are met.
- [ ] Monitor source health and provider caps; pause on repeated failure or stale provider terms.

**Evidence:** an observed pilot report meets the agreed usable-draft threshold and verifies safe recovery. Low source volume is reported, never filled with fabricated leads.

## Phase 2 — approved email and tracking

**Entry gate:** confirm O03 sender-account ownership/scopes and resolve privacy/retention O09; then pass fake-Gmail failure/race cases. Accepted O04–O06 define duplicate/address/reply rules. Sending defaults off.

### P2.1–P2.4 — Approval and delivery gateway

- [ ] Bind owner, sender, recipient, subject, body, draft version, action type, attachments, and policy version to an immutable digest.
- [ ] Reject missing, stale, reused, altered, cross-owner, or mismatched approvals.
- [ ] Recheck blocklist, opt-out, reply state, duplicate window, follow-up count, fact freshness, and exact bytes immediately before delivery.
- [ ] Create a durable delivery attempt and idempotency key before the Gmail call.
- [ ] On timeout, enter `send_unknown` and reconcile with Gmail before any retry.
- [ ] Test concurrent requests and crashes before/after the Gmail response.
- [ ] Request only required OAuth scopes after tests pass; keep send feature flag off by default.
- [ ] Perform a single controlled send only after owner approval of the exact recipient and content.

**Evidence:** fake-Gmail race/recovery cases pass; a controlled approved action matches the immutable approval; no blind retries or duplicate sends.

### P2.5–P2.7 — Replies and follow-ups

- [ ] Sync only owned outreach threads using the narrowest verified Gmail scope.
- [ ] Make reply events cancel all pending follow-up eligibility before classification.
- [ ] Pause follow-ups when reply matching/sync is uncertain or stale.
- [ ] Draft no more than two follow-ups at the planned intervals; require fresh QA and separate owner approval for each.
- [ ] Draft response suggestions for review; never send replies automatically.
- [ ] Enforce permanent opt-out and bounced-address suppression.

**Evidence:** reply, sync-gap, opt-out, bounce, stale approval, and third-follow-up cases block delivery.

### P2.8–P2.10 — Pipeline, job alerts, and calendar

- [ ] Derive pipeline states from auditable events; distinguish manually entered outcomes.
- [ ] Add only a user-selected Gmail alert label; do not scan the full inbox.
- [ ] Reuse Phase 1 source normalization and deduplication for alert links.
- [ ] Request free/busy only when needed and respect timezone.
- [ ] Require approval for exact calendar participants, time, and invite before event creation.
- [ ] Keep calendar write permission separate from mail sending.

**Evidence:** auditable state reconciliation; no whole-inbox ingestion; no unapproved invite or calendar mutation.

## Phase 3 — optional career assistance

- [ ] Add public inferred signals while keeping them distinct from confirmed vacancies.
- [ ] Build resume output only from current verified fact versions, with preview and source manifest.
- [ ] Build interview preparation only from a confirmed interview and current sourced company dossier.
- [ ] Build skill-gap advice from recorded job requirements and observed outcomes; label inference.
- [ ] Build weekly reports with denominators, cohort windows, and `unverified` when evidence is incomplete.
- [ ] Keep all generated material reviewable and free of unsupported claims.

**Evidence:** each feature has its own fixtures, provenance checks, and owner review; no new external action authority is introduced.

## Phase 4 — operations and polish

- [ ] Exercise overlapping schedules, provider outages, source failures, stale OAuth, missed reply sync, unknown sends, and recovery.
- [ ] Verify database backup, restore, migration rollback, and owner data export/deletion behavior.
- [ ] Add run/stage/source/cost/approval/send reconciliation metrics and actionable alerts.
- [ ] Confirm gateway can be disabled without losing state or audit history.
- [ ] Review current provider terms, quotas, regions, and costs before renewal or configuration changes.
- [ ] Improve keyboard/mobile review, filters, evidence navigation, and failure explanations.
- [ ] Add new sources or AI workers only after updating contracts, budget, provenance rules, fixtures, and decision log.

**Evidence:** runbooks have been followed successfully; operations are observable; owner can pause, recover, and review without developer intervention.

## Phase completion record

| Phase | Status | Evidence link | Open blockers | Owner review date |
| --- | --- | --- | --- | --- |
| 0 — Validate and prepare | In progress | `docs/18-deployment-and-operations.md`, `runner/uv.lock` | Owner preferences O02/O11; source/provider audit O08; fixtures/benchmark; runtime/environment evidence; documentation gate | — |
| 1 — Core review MVP | Not started | — | Phase 0 exit | — |
| 2 — Mail and tracking | Not started | — | O03, O09 and send-safety gate | — |
| 3 — Career assistance | Not started | — | Phase 2 data quality and feature choices | — |
| 4 — Operate and polish | Not started | — | Observed production behavior | — |

## First work sequence

1. Align Node, confirm a Docker-compatible runtime, and follow the local-only sequence in `28-phase-1-implementation-plan.md`.
2. Start P1.1 schema, then P1.2 typed contracts and the plain-Python workflow with synthetic fixtures/fake adapters; build the review-only UI against local Supabase. Fake mode verifies contracts, failure handling, persistence, and safety without relying on unverified real sources or consuming provider credits.
3. Collect Akash's profile/preferences and translate accepted O06/O07 rules into evaluation fixtures as those inputs become available.
4. Select a public source and AI route; verify account-specific access, terms, quotas and costs before any external call.
5. Build the 25-job fixture and run the bounded benchmark only after source/provider verification and owner review.
6. Add the live source adapter and provider behind separate explicit configuration only after their gates pass; keep send, mail and calendar disabled throughout Phase 1.
7. Complete the end-to-end review-only evidence; only after Phase 0 exit and manual-pilot review, consider read-only 6–12-hour polling under P1.9. Keep synthetic/fake mode as the default.

For package-level scope, dependency notes, and exit demonstrations, see `24-phase-by-phase-build-plan.md`. This checklist is not evidence that any phase or product feature has been implemented.
