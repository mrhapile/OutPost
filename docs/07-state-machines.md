# State machines and invariants

Use explicit records instead of one overloaded status field. State changes are transactional, recorded once in audit, and idempotent by event ID. The UI may project a combined pipeline stage, but it cannot create hidden state changes.

The deterministic orchestrator and worker dependencies are defined in `15-api-and-job-contracts.md`. Persist the following execution state separately from opportunity/draft lifecycle state:

| Entity | States | Invariant |
| --- | --- | --- |
| Pipeline run | `queued → running → completed/partial/failed/cancelled` | One run ID, versioned Python workflow and bounded lease; overlapping scheduled runs are prevented. |
| Stage execution | `blocked → pending → running → completed/failed/retryable/needs_human/skipped` | Required dependencies must have committed results before execution; completed outputs are immutable and addressable by stage/version/input digest. |

A partial stage failure does not erase successful independent results. Retry only the failed/retryable stage after revalidating its inputs; downstream stages remain blocked until dependencies are satisfied. Unknown external side effects use explicit reconciliation states rather than ordinary retry.

| Entity | States and allowed progression | Exceptional/terminal behavior |
| --- | --- | --- |
| Opportunity | `found → normalized → filtered/scored → researched → draftable`; scores 1–2 can be `hidden`, score 3 `stretch` | `blocked`, `stale`, `source_error` hold; inferred signal never silently becomes confirmed vacancy. |
| Draft | `creating → checked → pending_review → approved → sending → sent` | `needs_human`, `rejected`, `deferred`, `superseded`, `send_unknown`, `failed`. Editing creates a new version; old approval cannot apply. |
| Approval | `pending → approved` or `rejected` | Immutable approval tuple; `invalidated` is derived if content/recipient/sender/version differs. Approval consumed by one delivery action only. |
| Contact | `candidate → verified/research_only → contactable → replied` | `blocked`, `opted_out`, `bounced` disallow send. Reply state stops the current sequence immediately. |
| Thread | `unsent → send_unknown/sent → replied/no_response → closed` | Unknown send outcome cannot be retried blind; reconcile first. |
| Follow-up | `ineligible → eligible → drafted → pending_review → approved → sent` | `cancelled` on reply, block, stale approval, max count, changed recipient or deadline. |

**Cross-record invariants:** Every sent message references exactly one approved immutable version, recipient, sender and action type; approval cannot be shared across messages. Any reply event supersedes pending follow-ups before send. A contact/role pair in the rolling 30-day window is exclusive under O04. Sending after `opted_out` is forbidden. `sent_at` and Gmail IDs are monotonic; `send_unknown` is neither sent nor safe to retry. A transaction or durable outbox reconciles the DB/Gmail boundary. Explicit manual sends are separate events. Source: System Design §§5–6,9–10; Goals §3; Templates p.1.
