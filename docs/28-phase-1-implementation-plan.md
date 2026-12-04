# Phase 1 implementation plan

**Status:** build plan; implementation has not started. Phase 1 may begin with local, synthetic data and fake providers while Phase 0 account/source research continues. This isolates engineering verification from unconfirmed account access, job-source coverage, owner profile facts, and provider billing/data terms; fixtures also let us reproduce malformed outputs, timeouts, retries, and safety failures. Fake mode is temporary development infrastructure, not the product goal. Live source polling, real model calls, scheduled runs, and all outbound actions remain gated by evidence and activation review. Phase 1 never receives Gmail send credentials. See decisions A03 and the gates below.

## Outcome

Akash signs in to an owner-only review app. A manual run moves a sourced opportunity through deterministic filters, fit triage, evidence-backed company/contact research, a truthful draft, and code-owned quality checks into a review queue. The owner can inspect evidence, edit, reject, defer, or mark an application manually. The workflow is resumable and auditable. There is no email-send path.

## Start boundary

### Safe to build now

- Local Supabase schema/migrations, owner-scoped policies, synthetic seed data, and fake-provider test adapters.
- Typed contracts and a fixed plain-Python workflow whose stages call code-owned services. No agent chooses the next stage or has tools for policy, database mutation, approval, or delivery.
- Review-only UI and auth against a local Supabase stack.
- Budget interfaces and fake usage records, with all real AI providers disabled.

### Blocked on remaining Phase 0 evidence

- Real job source adapter and real role sample: source selection, current access/terms, and P0.5 fixtures.
- Any model/provider call: exact provider/model, account evidence, data terms, free-credit/budget cap, and P0.6 benchmark.
- Scheduled/pilot runs: Phase 0 exit review, real source/provider verification, local end-to-end safety evidence, and explicit P1.9 activation review.
- Real profile-based ranking or drafting: verified owner facts and preferences. Until then use clearly synthetic fixtures only.

## Implementation sequence

| Step | Scope | Implementation tasks | Acceptance evidence |
| --- | --- | --- | --- |
| 0. Runtime and local services | Prepare a repeatable developer environment. | Use Node `26.13.1` from `.nvmrc`; use Python `3.14.10` from `.python-version`; keep npm and uv lockfiles authoritative. Add the Supabase CLI as a pinned project dev dependency. Run local Supabase with a Docker-compatible runtime. Keep `.env.local` ignored and use local-only keys. | Fresh checkout can install locked packages, start local services, and stop them; no hosted project, provider key, or outbound permission is needed. |
| 1. Database contract and migrations (P1.1) | Implement the minimum owner-scoped schema from `14-data-model.md`. | Add ordered migrations for owner/profile facts and preference versions, source registry and evidence snapshots, companies, opportunities, contacts, draft versions, QA results, usage reservations/ledger, audit log, suppression events, pipeline runs/stage executions, and separate immutable `approval_events`/`delivery_attempts` required by P04. Add stable source/role identities, foreign keys, indexes, uniqueness, UTC timestamps, and owner-scoped RLS. Seed only synthetic owners/jobs/contacts. | Migrations apply and recover on disposable local data; wrong-owner read/write attempts are denied; duplicate source identity is rejected; historical fact/draft/approval/delivery records cannot be silently overwritten. No delivery code is built. |
| 2. Typed contracts and fake adapters | Define all pipeline inputs/outputs before provider integration. | Keep versioned JSON Schemas in `contracts/` as the cross-language contract; use Pydantic in Python and a TypeScript JSON Schema validator in the web layer. Create fake source/model interfaces returning fixture-controlled data, failures, timeouts, malformed JSON, and usage. | Contracts reject missing provenance, invalid enums, oversized fields, untrusted privileged fields, unsupported fact IDs, and invalid states. All examples are synthetic or public and cited. |
| 3. Deterministic orchestration and budget shell (P1.2–P1.3) | Run the fixed workflow manually and safely. | Implement the versioned workflow from `15-api-and-job-contracts.md` in plain Python (`asyncio` for the permitted research fan-out). Code owns stage order, permissions, budgets, retries, leases, idempotency, and persistence. Persist run/stage records in OutPost tables; do not introduce a second checkpoint store. Add a fake-only budget reservation/reconciliation interface. | Fake run reaches queue; a failed stage resumes from committed work; duplicate/concurrent run is contained; downstream stages cannot run before dependencies; budget cap stops calls; all worker proposals are validated before state changes. |
| 4. Review UI and owner boundary (P1.8) | Make the review path usable without external mail access. | Add Supabase Auth with server-side cookie handling, owner allowlist/authorization, protected routes and server-side data access. For manual runner calls, evaluate the report's proposal to forward a short-lived authenticated owner JWT through a server-only internal boundary and preserve RLS context. Do not treat a caller-set `owner_id` session variable as identity proof. Before any scheduled runner, separately validate a least-privilege database role and its RLS behavior. Build queue, lead detail/evidence view, draft editor, approve-for-record/reject/defer controls, and manual application event. Show direct-apply vs careers-page path, compensation as stated or `not disclosed`, fit tier/reasons, source dates, contact provenance, and QA findings. Do not expose any delivery action or send credential. | Signed-out and unauthorized requests see no owner data; cross-owner tests fail closed; page is usable on desktop/mobile and keyboard; stale edits invalidate QA; reviewer actions have audit history; manual application is distinct from email delivery. |
| 5. Source and fit pipeline (P1.4–P1.5) | Connect one verified public source only after Phase 0 source selection. | Build the adapter behind an allowlist, read-only public API, bounded pagination and rate limits. Store raw evidence snapshots and retrieval times; normalize identity; validate that application links resolve to the same role. Apply deterministic hard filters and duplicate/suppression checks first; then call the selected fit worker using only verified preference snapshots and cited job text. | Replay fixture proves idempotence, distinct roles remain distinct, prohibited source paths are rejected, redirects/role mismatches are not presented as direct apply, and missing preferences stay unknown. This step waits for P0.3/P0.5. |
| 6. Company/contact evidence (P1.6) | Research bounded public evidence after company normalization. | Retrieve only approved public pages; preserve exact URL, date, content span and evidence ID. Run separate bounded company-summary and contact-finding tasks; permit empty contact results. Keep guesses distinct from public verification and use owner-confirmed guessed emails only under accepted P02/O05 provenance. Cache company evidence for at most 30 days and refresh stale role-critical facts. | Every dossier/contact claim resolves to evidence; two roles at one company reuse current facts; empty or failed research is explicit; no guessed contact becomes publicly verified. |
| 7. Draft and quality gate (P1.7) | Produce truthful review-only drafts from cited evidence. | Give the draft worker only current immutable owner fact versions, the role, sourced company facts, and contact results. Require claim/evidence IDs and explicit unknowns. Run deterministic checks for unsupported facts/numbers, stale claims, placeholders, wrong role/contact, opt-outs, and policy violations. Optional semantic critique only adds flags; it cannot clear a deterministic failure. Allow at most two bounded revisions. | O07 usability is scored separately from schema validity; no unsupported claim reaches the queue; owner edits create a new version and trigger recheck; no model can approve, send, alter suppression, or change spend caps. |
| 8. Vertical slice and Phase 1 completion | Prove the review-only product end to end with approved fixtures. | Exercise one sourced job through the complete pipeline, then the 25-job benchmark after Phase 0 approvals. Run failure, resume, access-control, prompt-injection, duplication, and cost-cap cases against fakes. Review UI corrections/rejections and record sample denominators. After Phase 0 exit, local end-to-end evidence, and manual-pilot review, P1.9 may enable read-only polling every 6–12 hours behind an explicit owner-controlled flag. | Phase 1 exit: sourced opportunity reaches checked owner review; evidence and audit are inspectable; owner can correct/reject; no send capability exists; no invented facts; budget/provenance/access tests pass. Report source coverage honestly and measure the ≥80% usable-draft target separately from 50%+ unedited approval. |

## Runtime and package plan

Install dependencies in the repository at the step that needs them and commit lockfile changes. Do not ask the owner to install Python packages globally.

| Area | Planned package/tool | When | Notes |
| --- | --- | --- | --- |
| Python orchestration | Python standard library (`asyncio`) | Step 3 | Keep the stage sequence explicit and code-owned. No LangChain or LangGraph package is planned for the current MVP per A03. |
| Python schemas | `pydantic` | Step 2 | Validate against the canonical JSON Schemas in `contracts/`; lock the exact compatible resolution in `uv.lock`. |
| Workflow persistence | Existing `pipeline_runs` and `stage_executions` tables | Step 1/3 | These tables own progress, attempts, input digests, and resumable stage outputs. Add no separate workflow checkpoint package unless a future accepted decision demonstrates a concrete need. |
| Web auth/client | `@supabase/ssr`, `@supabase/supabase-js` | Step 4 | Server-side cookie/session handling for Next.js. Keep keys server-side unless explicitly designated publishable. |
| Web validation | `ajv` | Step 2/4 | Validate the same versioned JSON Schemas used by the Python runner; do not maintain duplicate TypeScript-only schemas. |
| Local database/migrations | Supabase CLI + Docker-compatible runtime | Step 0/1 | CLI should be project-pinned. Docker Desktop or OrbStack is a one-time machine prerequisite; no hosted Supabase project is needed for local schema work. |
| Python Supabase SDK | Defer | Only if an explicit access design requires it | Do not add `supabase-py` by default. First settle the runner's least-privilege database access boundary; avoid a broad service-role key that bypasses RLS. |

## Owner preparation

1. Align the project and active terminal to Node `26.13.1`; `.nvmrc` now records `26.13.1`. The current execution shell previously reported `26.7.0`, so verify the active runtime after switching.
2. If not already available, install and start Docker Desktop or OrbStack. Supabase's local stack needs a Docker-compatible runtime in its standard supported workflow.
3. No global Python packages, LangChain/LangGraph packages, Supabase SDK, database GUI, or provider keys need to be installed in advance. I can add and lock repository dependencies when their implementation step begins.
4. Do not connect a hosted Supabase project, add provider/API keys, or enable mail/calendar credentials before their specific Phase 0/2 gates. Any Phase 1 scheduled polling must remain read-only and off until the P1.9 review.

## Decisions to keep explicit during implementation

- **Workflow state:** plain Python coordinates execution; OutPost tables store owner-visible entities, audit, usage, and business stage outcomes. Never use agent memory as the source of truth.
- **Database access:** the JWT-forwarding manual-runner and restricted-role scheduled-runner patterns are proposals, not yet selected. Prove owner isolation before live data; do not rely on a caller-set session variable as identity proof, and never put Supabase `service_role` credentials in the browser or grant them to model workers.
- **Auth boundary:** authenticate the owner in Next.js; the runner is an internal service and accepts only authenticated, validated run requests.
- **Mock-to-live switch:** fake adapters are the default. A live source/provider needs a separate explicit configuration, verified account/terms/budget, fixture pass, and owner review.
- **No send path:** no Gmail send client, OAuth send scope, send API route, or UI send control is included in Phase 1.

## Implementation references checked 2026-12-04

- The research report compared plain Python, LangGraph, and LangChain plus LangGraph. A03 selects plain Python because the current stage sequence is fixed and OutPost already persists run/stage state. Checkpoint security advisories are defense-in-depth concerns for checkpoint-store write access, not evidence of a general unauthenticated vulnerability; they are not the primary reason for this choice.
- Node.js `26.13.1` is the project pin following the November 11, 2026 security release; recheck the supported patch before hosted deployment.
- Supabase's Next.js SSR path uses `@supabase/ssr` with `@supabase/supabase-js`: [Supabase SSR setup](https://supabase.com/docs/guides/auth/server-side/creating-a-client?framework=nextjs).
- Supabase local development uses its CLI and a Docker-compatible runtime in the standard workflow: [Supabase local development](https://supabase.com/docs/guides/local-development).
- Next.js currently documents Node.js 20.9 as the minimum; this project retains its stricter pinned runtime target: [Next.js installation](https://nextjs.org/docs/app/getting-started/installation).
