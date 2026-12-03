# Data model

Status: logical contract, not a deployed schema. Use UUID primary keys, UTC timestamps, schema migrations, foreign keys and restrictive row-level policies. Owner-specific data is isolated by `owner_id`. Exact SQL types/indexes are decided during implementation without weakening these constraints. The deterministic orchestrator and bounded worker architecture is canonical in `15-api-and-job-contracts.md`. Durable run/stage state is required so the system can resume without relying on model memory.

| Entity | Required fields / relationship | Integrity |
| --- | --- | --- |
| `student_profile_facts` | owner, stable fact ID, version, exact claim, evidence, verification/expiry, usage | Only verified current version is draftable; history retained. |
| `companies` | normalized domain, name, source-linked dossier, fetched/expiry, block flag | Unique domain per owner, aliases tracked. |
| `opportunities` | source/external ID, canonical URL, direct application URL/path type and verification time, company, title, location, stated compensation with currency/period/source or null, certainty, fit tier/reasons, stage, timestamps | Unique source key and URL aliases; no signal/vacancy conflation or invented stipend. |
| `contacts` | company, name, role, hiring relevance to opportunity, evidence URL, email nullable, provenance/confidence, suppression/bounce | Address or role relevance not implied by name; suppression checked at gateway. |
| `outreach_drafts` | opportunity, contact, sender, action type, subject/body, version, fact/source IDs, QA, status, count | Version immutable after approval; snapshots for audit. |
| `email_threads` | initial draft, Gmail thread/message IDs, received/reply state, classification, follow-up count | Gmail IDs unique where present; unknown send state explicit. |
| `usage_ledger` | call ID, provider/model, tokens, estimated/actual charge, currency, status, timestamp | Append-only; reservations and reconciliation enforce cap. |
| `audit_logs` | actor, action, entity/version, time, input/output hashes, outcome | Append-only for agents; avoid storing secret/full personal payload. |
| `approval_events` (required by accepted P04) | owner, draft/version, sender, recipient, action, exact digest, time, policy version | Unique immutable authorization, never transferable. |
| `delivery_attempts` (required by accepted P04) | approval, unique action key, state, Gmail marker/IDs, attempted/reconciled time | Uniqueness and outbox recovery; `unknown` not retryable blind. |
| `source_registry` (additional or config) | source policy, endpoint, terms check, cadence, health | Disable prohibited or failing sources. |
| `suppression_events` (additional or contact history) | scope, reason, evidence, effective time | Contact and company blocks survive draft deletion. |
| `pipeline_runs` (additional) | owner, run ID, graph/contract version, profile/preference snapshot references, status, start/end, lease, summary | Unique run ID; lease prevents overlapping runs; terminal/partial status is explicit. |
| `stage_executions` (additional) | run, stage key/version, input digest, status, attempt count, output reference, failure code, provider/model metadata, start/end | Idempotency key includes run, stage, contract version and input digest; dependencies must be complete; immutable completed output cannot be overwritten. |

A contact may have multiple addresses with separate provenance; normalize identity without erasing source evidence. `cited_fact_ids` on a draft must reference immutable fact versions plus source snapshots. The PDF's `canonical_url`, `status_certainty`, triage and company 30-day cache map directly into opportunity/company records. Draft statuses `pending_review`, `approved`, `rejected`, `sent` require the richer state in `07-state-machines.md`. Never delete suppression, approvals or delivery attempts merely because a seven-day feed window ends.

Stage input/output bodies should be minimized and access controlled; routine logs retain digests and status, not prompt dumps. Usage remains in `usage_ledger`, while stage records reference ledger call IDs. Retention and data export/deletion durations are O09, not specified in PDFs. Define migration up/down and backup restore tests before production data. Source: MVP §4; Templates p.1; System Design §§3,5–6,10.

`application_events` (or a typed audit projection) stores owner-recorded application time, opportunity and exact application URL separately from email sends. The future freelance track needs its own prospect/problem schema and cannot reuse a job posting as evidence of a buying need without review.
