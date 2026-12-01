# API and scheduled-job contracts

Status: interface design, not implemented endpoints. Request/response schemas are versioned; validation failures never mutate send state. Authentication is mandatory for all owner endpoints; background jobs use separate least-privilege service identity. Never place provider keys in browser bundles.

| Operation | Input → output | Failure / invariant |
| --- | --- | --- |
| `poll_sources(run_id)` | enabled registry → normalized sourced items + source health | One source failure does not abort others; bounded pages/time. |
| `triage(opportunity_id, profile_version)` | cleaned post → typed score/reasons | Unknown preferences cannot become a positive assumption. |
| `research(company_id)` | public sources → linked facts/cache expiry | Invalid evidence → `needs_human`, no fabricated fact. |
| `find_contacts(company_id)` | public sources → zero or more evidenced contacts | Guess not `verified_public`. |
| `draft(opportunity_id, contact_id, fact_versions)` | evidence → draft version + QA verdict | Failed QA never `pending_review`. |
| `GET /queue` | owner session → paginated drafts and evidence | Only owner's rows, no hidden secret fields. |
| `POST /drafts/{id}/review` | version + edit/reject/later/approve + expected version | Optimistic conflict on stale version; edit rechecks QA. |
| `POST /deliveries` | approved draft ID + approval ID + action key | Gateway checks R01–R09, returns sent/unknown/rejected; never arbitrary body. |
| `sync_replies(cursor)` | Gmail cursor → reply events + cancellations | Duplicate messages idempotent; uncertain thread pauses follow-ups. |
| `plan_followups(now)` | eligible sent threads → draft candidates | No send, at most two, any reply cancels. |
| `GET /usage`, `/audit`, `/pipeline` | owner session → projections | Exclude sensitive raw content where unnecessary. |

All mutations log actor, time, entity ID, version, outcome and idempotency key. Each runner step checkpoints in Postgres and can resume without repeating a completed side effect. Use bounded retry/backoff for transient errors, schema failure to quarantine, and explicit human-review state for uncertainty. Job poll every 6–12 hours is a proposed cadence, not a promise of exact cron timing. Detailed request schemas and HTTP status codes will be formalized alongside implementation while preserving these contracts. Source: System Design §§3–6,9; Templates p.1; MVP §§1–4.
