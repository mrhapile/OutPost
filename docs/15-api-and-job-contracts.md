# Pipeline architecture and job contracts

Status: accepted architecture decisions A01 and A03, recorded 2026-12-04. This is a design specification, not implemented behavior. The canonical workflow is a deterministic, persisted Python pipeline with bounded workers. It does not use open-ended agent planning, shared conversational memory, agent-to-agent delegation, LangChain, or LangGraph.

## Architecture decision

One code-owned Python orchestrator controls the fixed stage order, permissions, retries, checkpoints, budget reservations, and state transitions. `asyncio` may run independent company/contact research concurrently after company identity is normalized. AI workers receive only the typed input needed for one task and return typed proposals. They cannot choose or skip stages, mutate policy, change owner preferences, approve content, send messages, or edit audit history.

The workflow is stable and validated in code. A model cannot generate or alter a `PipelinePlan`. The owner may tune approved configuration values, but those values are validated and versioned before a run. Every run records the workflow/version and stage outcomes.

```mermaid
flowchart TD
    A["Poll and normalize sources"] --> B["Deterministic filters and dedupe"]
    B --> C["Fit triage worker"]
    C --> D["Company research"]
    C --> E["Contact research"]
    D --> F["Draft worker"]
    E --> F
    F --> G["Code checks and QA critique"]
    G --> H["Owner review"]
    H --> I["Separate guarded delivery gateway"]
```

The graph expresses dependencies, not permission to automate external actions. Phase 1 ends at owner review and has no Gmail send credential. Phase 2 delivery is a separate gateway contract in `12-approval-and-send-safety.md`.

## Worker boundaries

| Stage / worker | Input | Output | Authority and failure behavior |
| --- | --- | --- | --- |
| Source adapters (code) | Enabled source registry, cursor | Normalized records with source IDs, timestamps, raw-evidence references and health | Public allowlisted retrieval only; one source failure does not abort others. |
| Filter and dedupe (code) | Normalized opportunity | Eligible, duplicate, stale, blocked, or quarantined result with reason | Deterministic; no model may override a hard filter or suppression. |
| Fit triage worker | Eligible opportunity, verified preference version | Typed score, reasons, cited job spans, uncertainty | Suggests fit only; unknown preferences remain unknown. Invalid output is quarantined. |
| Company research worker | Normalized company ID and code-fetched public evidence | Typed facts with source snapshot IDs, exact URLs, fetched dates and evidence spans | Summarizes provided evidence; no unsupported facts/contact identities. Missing evidence is an explicit empty/unknown result. |
| Contact research worker (code-led) | Normalized company ID, approved public sources | Zero or more contact candidates with role and address provenance | Retrieval and extraction are bounded; guesses remain research-only. Zero contacts is valid. |
| Draft worker | Opportunity, verified profile fact versions, sourced company facts, contact result | Subject/body proposal plus cited fact/evidence IDs and unresolved fields | Creates a draft proposal only; no send tool or authority to mark approved. |
| Quality checks (code + optional critic) | Draft version, immutable fact/evidence references, policy version | Deterministic verdict and optional semantic flags | Code rejects unsupported IDs/numbers, stale facts, placeholders, recipient issues and policy violations. A critic can add flags but cannot overrule a code failure or approve. |
| Owner review and delivery (application code) | QA-passed draft and exact action | Immutable owner decision; in Phase 2 a delivery attempt | Human approval is required for each exact recipient/content action. Only the separate gateway can call Gmail. |

An AI worker has no direct source-network tools unless a future decision explicitly grants a narrowly scoped retrieval capability. In the current design, code retrieves and snapshots source material; models interpret only the bounded evidence packet. Every factual output refers to evidence IDs, not a free-text claim that a source exists.

## Dependencies, concurrency, and checkpoints

Dependencies are enforced by the orchestrator, not inferred from worker prompts. `pipeline_runs` and `stage_executions` are the sole durable workflow checkpoint and progress mechanism; there is no separate framework checkpoint store. The supported dependency sequence is:

1. Normalize and deduplicate before triage.
2. Run company research and contact research concurrently only after canonical company identity is known.
3. Wait for both results, including explicit empty or failed outcomes, before drafting. A missing contact can still yield a review-only note, but never a send-ready draft.
4. Run deterministic QA and the optional semantic critic after a draft version exists.
5. Enter `pending_review` only after deterministic checks pass and all required evidence references are current.

Each stage has a stable stage key, contract version, input digest, status, attempt count, timestamps, output reference, and failure code. Persist stage outcomes before starting dependent work. A retry resumes from the last committed stage; it must not repeat a completed external side effect. A model timeout with unknown completion is recorded distinctly from a known failure. When safe idempotency cannot be established, pause for reconciliation instead of retrying blindly.

Independent stages may run concurrently only when their inputs are immutable and their writes are isolated. Parallel failure is recorded per stage. A failed contact lookup must not erase successful company research; a required dependency failure blocks drafting and leaves a resumable partial run. Stage outputs cannot overwrite one another or edit prior versions.

## Request and result contracts

All worker requests/results are versioned JSON schemas. Reject unknown enum values, oversized fields, missing required provenance, extra privileged fields, and malformed output. Store the schema version and model/prompt version with each result. Do not pass raw page dumps or full profile records to downstream stages. Prompts include bounded, quoted source text as untrusted data.

| Operation | Input → output | Failure / invariant |
| --- | --- | --- |
| `poll_sources(run_id)` | Enabled registry → normalized sourced records and source health | Per-source error isolated; bounded pages and time. |
| `filter_and_dedupe(record_id)` | Normalized record → eligible/duplicate/blocked/quarantined result | Code-owned; idempotent by source identity. |
| `triage(opportunity_id, profile_version)` | Eligible post and confirmed preference snapshot → typed score/reasons | Unknown preference cannot become a positive assumption; invalid output quarantined. |
| `research(company_id, evidence_snapshot_ids)` | Code-fetched public evidence → linked fact set/cache expiry | No source evidence means no fact; model cannot fetch or invent source IDs. |
| `find_contacts(company_id)` | Approved public source results → zero or more evidenced contacts | Guessed address is never `verified_public`. |
| `draft(opportunity_id, contact_result_id, fact_versions)` | Evidence and profile facts → immutable draft version | Draft only; deterministic validation follows; no send or approval capability. |
| `check_draft(draft_version_id)` | Draft and referenced facts/evidence → deterministic verdict plus optional critic flags | Code failure blocks queueing; critic cannot promote failed draft. |
| `GET /queue` | Owner session → paginated drafts and evidence | Owner-scoped rows; no secret fields. |
| `POST /drafts/{id}/review` | Draft version + edit/reject/defer/approve + expected version | Optimistic conflict on stale version; edits create a version and invalidate prior QA/approval. |
| `POST /deliveries` | Approved draft ID + approval ID + action key | Separate gateway validates R01–R09; accepts no arbitrary body; returns sent/unknown/rejected. |
| `sync_replies(cursor)` | Gmail cursor → reply events and follow-up cancellations | Duplicate messages idempotent; uncertain thread pauses follow-ups. |
| `plan_followups(now)` | Eligible sent threads → draft candidates | No send; at most two; any reply cancels. |
| `GET /usage`, `/audit`, `/pipeline` | Owner session → projections | Exclude sensitive raw content where unnecessary. |

All mutations log actor, time, entity/version, result, and idempotency key. Run and stage records are authoritative for progress; usage ledger and audit records remain append-only. Postgres checkpoints and leases prevent overlapping work. Detailed transport schemas and HTTP status codes are formalized during implementation without weakening these contracts.

## Alternatives and rationale

- **Autonomous supervisor that asks a model to plan agents:** rejected for MVP. The workflow is known in advance; model-generated plans add unpredictable steps and make safety review harder.
- **Free-form agent chat/shared memory:** rejected. It obscures provenance, expands prompt disclosure, makes retries hard to reproduce, and does not improve the approval boundary.
- **Run everything sequentially:** rejected as unnecessary latency. Only company research and contact research have independent inputs; parallelize this pair after company identity is fixed.
- **Agent manager as final safety authority:** rejected. A model-based critic may catch quality issues, but code enforces invariants and the owner approves exact outbound actions.

See `01-decision-log.md` A01 and A03 for accepted owner decisions, `14-data-model.md` for durable run/stage persistence, and `16-ai-and-cost-controls.md` for per-stage provider and budget rules. Source lineage: System Design §§3–10; MVP §§1–5; Goals §3.
