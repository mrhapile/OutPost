# OutPost phase-by-phase build plan

**Status:** implementation plan, not evidence of completed work. Updated with Akash’s lead requirements on 2026-12-02 and owner-approved architecture decisions A01/A03 on 2026-12-04. Phase 0 local scaffolding has started; OutPost product behavior has not been implemented. Critical policy and orchestration decisions are accepted; owner profile, source/provider evidence, evaluation fixture, and benchmark still block live Phase 1 inputs. Review `28-phase-1-implementation-plan.md` for the detailed safe-start sequence. The week ranges from the source PDF are rough planning estimates, not deadlines.

## How to use this plan

Complete each phase in order. Within a phase, finish a work package's acceptance evidence before its dependent package. Maintain a small task board with package ID, owner, status (`blocked`, `ready`, `in progress`, `verified`), decision IDs, pull request and test evidence. Do not mark a phase done because a screen exists; the end-to-end behavior and safety cases must pass. Record architectural deviations in `01-decision-log.md` and update the canonical requirement, contract and test together.

For item-by-item execution tracking, use `27-build-checklist.md`. Keep this document as the phase/package authority; the checklist expands its work into reviewable tasks and evidence.

**Cross-phase architecture and safety:** A01/A03 and the canonical pipeline contract in `15-api-and-job-contracts.md` always apply: one deterministic persisted Python orchestrator, bounded typed workers, no open-ended agent planning or agent-to-agent delegation, code-owned state/policy/budget/delivery, and parallel company/contact research only after company identity is fixed. R01–R09 in `02-product-requirements.md` always apply. No unapproved external action; no invented facts; any reply stops automated follow-ups; at most two follow-ups; rolling 30-day duplicate prevention; public access only; zero cash spend; external text is data; no committed secrets. Sending remains disabled through Phase 1. Feature flags must default off for all external actions until their gates pass.

| Phase | Outcome | Main dependencies | External effects |
| --- | --- | --- | --- |
| 0. Validate and prepare | Owner facts, decisions, current services and benchmark are verified | Documentation gate, owner answers | Test calls only within an approved credit cap; no outreach |
| 1. Core review MVP | Public jobs become checked, source-linked drafts in an owner-only queue | Phase 0, facts and free providers | Read public sources and AI calls; no send |
| 2. Mail and tracking | Exact approved actions can be sent and reconciled; replies stop follow-ups | Phase 1, OAuth, send safety decisions | Gmail and optional Calendar after explicit activation |
| 3. Growth | Inferred leads, truthful resumes, prep and advice | Reliable Phase 2 data, feature choice | No new auto-send capability |
| 4. Operate and polish | Stable scheduled operation, alerts and usable daily review | Observed production behavior | Existing approved capabilities only |

## Phase 0 — validate decisions and prepare the environment

**Goal:** make the specification buildable and test risky service assumptions without contacting candidates or companies. Source: `01`, `03`, `05`, `16`, `17`, `19`, `23`.

| Package | Work, in order | Deliverable and verification |
| --- | --- | --- |
| P0.1 Owner and scope | Akash Anand and intended Gmail sender are confirmed. Collect actual degree/year, skills, role types, locations, hours, start/blackout dates, stipend preference, weekly outreach cap and blocklist. Record factual basis for project claims without requiring evidence attachments in emails. | `03-profile-facts-and-preferences.md` has verified facts or explicit absences; O02/O03/O11 resolved for the features being activated. No PDF example copied as a real claim. |
| P0.2 Critical policy | P01–P07 and O06/O07 are owner-accepted; O04–O07 are resolved. Specify sender/account before any mail activation. | Accepted entries in `01-decision-log.md` with date, decision maker, reason and affected files; R01–R09 unchanged unless owner explicitly revises them. |
| P0.3 Provider/source audit | Verify current public source access/terms, Gmail/Calendar API availability and scopes, Supabase/Vercel/GitHub Actions free quotas, GitHub Student Pack status, AI model IDs/rates/limits/data terms, currency, credit expiry and balance. Check the exact account dashboard; do not rely on PDF estimates. | A dated source registry and provider matrix with links/evidence, checked quotas and fallback eligibility; O08/O09 narrowed. No payment card or paid route enabled. |
| P0.4 Repo/environment | Choose package structure and runtime versions, lock dependencies, define local/test/production separation, secret storage and CI. Sketch schema migration and rollback path. | A setup/runbook update in `18`, no secrets in Git; reproducible local/test start. Preparation work does not enable product scheduling. |
| P0.5 Evaluation fixture | Select 25 representative sourced jobs including senior, student, ambiguous, remote/location, missing fields and injection cases. Define JSON schema and human truth rubric; choose 25/25 or a larger sample with equivalent ≥98%. | Immutable fixture IDs, source dates, expected scores, provenance, review form and cost log. The ₹50 test ceiling is enforced before calls. |
| P0.6 Benchmark | Run small provider smoke calls and the bounded fixture evaluation once P0.3/P0.5 are ready. Inspect output and bill against dashboard. | JSON validity gate, zero invented facts, no cash charge, usage ledger reconciled. Any failure blocks scheduled activation and enters a test case. |

**Phase 0 exit:** documentation gate passed; owner-specific values needed for Phase 1 filled; providers/sources confirmed; benchmark and cost evidence recorded. If credits or APIs are unavailable, revise the route in the decision log and re-run only the affected evaluation. The owner screenshot shows ₹12,150.00 on 2026-12-02; verify its balance type, expiry and Token Factory usability. Do not infer named models exist today.

## Phase 1 — core discovery, research and review MVP

Build a vertical slice in test first: one public post → normalized opportunity → scored fit → evidenced dossier/contact → checked draft → owner queue. Local schema, synthetic-data workflow, and review UI may start while Phase 0 source/provider research continues; real source/provider work and scheduled runs wait for the relevant Phase 0 evidence and review. Phase 1 never requests Gmail send scope. Detailed sequence: `28-phase-1-implementation-plan.md`. Source: `04`, `06`, `08`–`12`, `14`–`20`.

### 1A. Data and control foundation

| Package | Work | Done when |
| --- | --- | --- |
| P1.1 Database | Migrate profile facts, companies, opportunities, contacts, drafts, usage ledger, audit, source registry, suppression history, `pipeline_runs` and `stage_executions`. Include the separately immutable approval and delivery-attempt records required by accepted P04. Enable per-owner row policies and unique source keys. | Migration up/down tested on disposable data; cross-owner reads/writes denied (T12); provenance, immutable fact versions and run/stage checkpoints persist. |
| P1.2 Deterministic orchestrator | Implement the fixed, versioned Python workflow from `15-api-and-job-contracts.md`; validate dependencies in code, issue run IDs, persist each stage, lease against overlap, bound retries and log structured status. Workers return proposals only and cannot choose stages or mutate state. | A crash resumes from committed stage output; an unmet dependency blocks downstream calls; independent company/contact research can finish separately; no secret or raw prompt dump in logs. |
| P1.3 Budget router | Implement preflight reservation, token/output/thinking caps, actual usage reconciliation, alerts and only currently verified free fallbacks. | At cap no AI call or paid fallback (T10); invalid output/429/all-provider failures produce safe waiting/review state (T13). |

### 1B. Find and judge

| Package | Work | Done when |
| --- | --- | --- |
| P1.4 Public adapters | Start with one verified board API, then add remaining approved sources. Capture direct role application URL or labelled careers page, stated stipend/currency/period, date, location and raw evidence. | Poll idempotently, verify apply-link role/redirect, skip prohibited paths; duplicates collapse without merging distinct roles (T11/T16/T17). |
| P1.5 Fit filter | Implement deterministic seniority/3+ year rule with intern/student/founder's-office exception and confirmed preference filters. Then typed 1–5 AI score, explainable relative priority tier, evidence confidence and reasons. | Scores 4–5 advance, 3 visible, 1–2 hidden with reason; no fabricated acceptance percentage; unknown preference remains unknown (T18). |

### 1C. Research, drafting and owner review

| Package | Work | Done when |
| --- | --- | --- |
| P1.6 Dossier/contact research | Once company identity is normalized, run code-led public company research and contact research as independent bounded stages; store evidence snapshots and exact URL/date, cache by company for ≤30 days, allow zero contacts and distinguish public email from guess. | Two roles at one company reuse current dossier; results checkpoint independently; missing/stale evidence and guesses cannot become send-ready (T04, T22, T24). |
| P1.7 Draft/checker | Draft worker receives only immutable fact versions, current source-linked company facts, and contact result; populate T1–T3 and return cited IDs. Code performs deterministic checks; optional semantic critic flags issues but cannot promote failed output. At most two revisions. | T03/T04/T14/T20/T24 reject fabricated, unlisted, stale, privileged or placeholder claims; only code-validated drafts reach `pending_review`. |
| P1.8 Review UI | Owner-only lead card separates Apply and optional Outreach; show verified link/path type, role-relevant contact, stated stipend or `not disclosed`, fit tier/reasons, evidence, draft review, meter and blocklist. | Keyboard/mobile review works; no fake salary/probability, stale edits recheck, no Gmail send credential (T16–T18). |
| P1.9 Scheduled pilot | Turn on 6–12-hour polling after Phase 0 and local E2E pass; collect sampled human usability judgments and source-health/cost observations. | Observe about 10 real sourced jobs/day under the selected source conditions and ≥80% usable drafts in a defined sample; record denominators and failures. If supply is lower, report source coverage rather than fabricate opportunities. |

**Phase 1 exit:** one sourced job can travel end to end to a checked review draft; no external send is possible; budget and provenance tests pass; the owner can correct and reject outputs. The 80% sample target is distinct from the weekly 50% unedited-approval measure.

## Phase 2 — approved email, replies and pipeline

**Prerequisite:** confirm O03 sender account/OAuth scopes, resolve O09, and pass fake-Gmail race tests. O04/O05/O06 duplicate/address/reply semantics are accepted. Enable sending behind a separate off-by-default flag. Source: `06`, `07`, `12`–`15`, `17`–`20`.

### 2A. Exact approval and delivery gateway

| Package | Work | Done when |
| --- | --- | --- |
| P2.1 Approval event | Bind owner, sender, recipient, subject, body, draft version, action type, attachment set and policy version to an immutable digest. Recheck QA after edit and expire stale approvals. | Changed field, recipient, version or reused approval fails T01; approval UI shows exact content. |
| P2.2 Duplicate/stop guard | Canonicalize role and contact, enforce accepted rolling-30-day scope with database locking, check blocks, replies, bounces and follow-up count immediately before delivery. | Concurrent requests yield at most one send (T05); T07–T09 block unsafe follow-ups and opt-outs. |
| P2.3 Gmail outbox | Create durable unique attempt and recoverable Gmail marker before the external call. Save returned message/thread IDs. On timeout enter `send_unknown`, reconcile against Gmail, and retry only after proven absent and reviewed. | Crash/retry matrix T06 passes; sent UI cannot claim success on unknown outcome; audit count matches confirmed sends. |
| P2.4 Controlled activation | Request only required mail scopes after test pass, connect the chosen account and run a single owner-approved live send with explicit recipient. | Message content and recipient match approval; no duplicate, cash charge or unapproved external action. Keep gateway switchable off immediately. |

### 2B. Replies and follow-ups

| Package | Work | Done when |
| --- | --- | --- |
| P2.5 Thread sync | Read owned thread replies, handle cursors and duplicate webhook/poll events, classify for display. Any reply event cancels all pending follow-up eligibility before classifier output. | T07 passes for early/late/uncertain reply; sync gaps pause follow-ups, not ignore them. |
| P2.6 Follow-up drafts | Generate T4 around day 5 and T5 around day 12 only with no reply and under count two; obtain distinct QA and owner approval for each. | T08 rejects third/stale message; new profile evidence and opt-outs rechecked at gateway. |
| P2.7 Response actions | Draft interested/interview/not-now replies and show opt-out suppression; owner approves exact reply. Apply P03/O06: later check-ins after “not now” are new separately reviewed actions; generic “not interested” closes the thread; explicit “do not contact” permanently suppresses the person. | No reply automatically generates a send; explicit opt-out remains permanently suppressed. |

### 2C. Tracking and optional connected inputs

| Package | Work | Done when |
| --- | --- | --- |
| P2.8 Pipeline | Project found/drafted/sent/replied/interview/offer/closed from events, with manual notes distinctly labelled. | Gmail states reconcile with audit, unknown sends visible, no invented outcome. |
| P2.9 Gmail job alerts | Read only an owner-selected alert label; extract source links and dedupe through P1 ingestion. | No entire-inbox scanning or unsourced opportunity. |
| P2.10 Calendar | Request free/busy only as needed; suggest real time slots with timezone; create event only after approval for exact participants/time/invite. | T15 passes; no event on guessed interview or expired scope. |

**Phase 2 exit:** zero unapproved/duplicate sends in controlled tests and observed live actions, any reply cancels follow-ups, max two approved follow-ups, opt-outs and bounces suppress delivery, Gmail uncertainty is reconciled before retry. Feature flag stays off if any invariant fails.

## Phase 3 — hidden openings and career assistance

These are separable increments. Each can ship after its own test; none weakens R01–R09. Source: `04`, `05`, `08`, `14`, `19`, `21`, `22`.

| Package | Work | Done when |
| --- | --- | --- |
| P3.1 Signal watcher | Add verified public launch, funding and public hiring-signal sources; store `inferred_signal` with provenance, never `confirmed_vacancy`. | T11 and a human sample show no signal portrayed as a job. Any outreach still follows Phase 2 approval. |
| P3.2 Resume tailor | Build one-page role-specific PDF from verified current facts only, with a traceable fact/version manifest and preview. | Every number/project is evidenced, stale facts invalidate output, zero invented claims in sample. |
| P3.3 Interview coach | Generate one-page prep from confirmed interview, current company dossier and verified projects; separate likely questions from actual company claims. | No fabricated interview details; owner can correct before use. |
| P3.4 Skill-gap advisor | Aggregate *recorded* role requirements and actual outcomes; distinguish observed requirements, self-assessed gaps and inference. | No invented rejection reason; links back to source listings and offers a concrete learning suggestion. |
| P3.5 Weekly review | Compute metrics from `22-metrics-and-review.md` with denominators/cohorts and verified billing. | Reply rates, unedited approvals and costs show sample size and `unverified` when data is incomplete. |

**Phase 3 exit:** each activated feature has provenance, privacy and truth review; no inferred signal becomes a vacancy; tailored outputs contain only current fact versions.

## Phase 4 — reliable operation and polish

| Package | Work | Done when |
| --- | --- | --- |
| P4.1 Reliability | Exercise overlapping cron, provider outage, source zero count, database restore, expired Gmail OAuth, missed reply sync and unknown send recovery. | Runbooks in `18` reproduce recovery; two failed runs trigger alert; send gateway can be disabled without losing state. |
| P4.2 Observability | Add source counts, run success, spend/balance reconciliation, QA sampling and sent-vs-approved safety counters. | Alerts at 50/80/95/100% credit and on any safety violation; no false “₹0” if provider data stale. |
| P4.3 Review ergonomics | Improve mobile/keyboard flow, evidence links, queue filtering, empty/error explanations and optional briefing. | Human can review a small daily queue quickly without losing fact provenance; accessibility checks pass. |
| P4.4 Cost and retention | Tune caching and prompt size; review owner-approved retention/export/deletion policy; recheck current free tiers and no-card setting periodically. | No paid transition, privacy decisions implemented, backup/restore verified. |
| P4.5 Controlled growth | Add a source or AI step only behind a contract, budget estimate, provenance check, fixture and phase review. | Existing R01–R09 negative tests still pass and new capability is documented. |

**Phase 4 exit:** scheduled runs are observed over a meaningful period with recovery evidence, audits reconcile, budgets and source terms remain valid, and owner can operate the system without a developer for routine review.

## Dependencies and stop conditions

1. Owner identity/facts → fit and drafts. No real sender data is inferred from PDF examples.
2. Current provider/source validation → any scheduled collection or AI calls. A free-tier change can block activation.
3. Data ownership, audit, approval and delivery schema → Gmail gateway. Do not retrofit the send guarantee around a live sender.
4. Fake Gmail concurrency/retry tests → send-scope request → controlled live send. Unknown outcomes stop retries.
5. Reply sync correctness → follow-up automation. If reply reading is down, pause follow-ups.
6. Phase 2 data quality → Phase 3 advice and metrics. Missing outcomes remain unknown.

Stop the affected path immediately on an unapproved/duplicate send, unresolved Gmail outcome, opt-out mismatch, unexpected cash charge, exposed secret or provider policy change. Preserve logs/evidence, disable the relevant flag, reconcile and retest before resuming. Source: `18-deployment-and-operations.md` and `19-test-and-acceptance-plan.md`.

## Immediate next actions

- Collect remaining owner answers and factual basis for O02–O09 and O11; record decisions in `01-decision-log.md` and facts in `03-profile-facts-and-preferences.md`.
- Verify current provider and source claims in a dated Phase 0 matrix before spending credits or configuring scheduling.
- Continue the Phase 1 local-only foundation using `28-phase-1-implementation-plan.md`; keep live sources, model calls, and scheduling gated until Phase 0 evidence and review are complete. Use A01 and T20–T24 as architecture acceptance criteria.

## Future Phase 5 — freelance client discovery (separate roadmap)

After the internship workflow is usable, collect Akash’s real service portfolio, target B2C/B2B segments and allowed public sources. Then define public problem evidence, client fit, distinct pipeline, privacy/terms and exact outreach approvals in `26-freelance-expansion.md`. No freelance prospecting or outreach is part of Phases 0–4.
