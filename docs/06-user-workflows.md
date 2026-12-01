# User workflows

Status: specified behavior, subject to the owner decisions in `01-decision-log.md`. External actions always pass `12-approval-and-send-safety.md`.

## Discovery to review (Phase 1)

1. Scheduled runner polls registered public sources; normalizes URLs, records provenance and filters duplicates/stale/senior roles.
2. Triage applies verified owner preferences, records score 1–5 and reasons. Scores 4–5 may continue; 3 is visible without an automatic draft; 1–2 are hidden with audit reason.
3. Research loads a fresh ≤30-day dossier or fetches public company facts; contact finder may return zero people.
4. Drafter uses evidenced facts, checker rejects unsupported claims and attempts at most two rewrites. Only a passed draft enters `pending_review`.
5. Queue shows source, score, evidence, recipient/address provenance, factual claims, content and cost. Owner can edit, reject, defer or approve. In Phase 1 approval records intent for review only; there is no mail send path.

## Approval to send (Phase 2)

1. Owner sees the exact sender, recipient, subject and body. Approve creates an immutable, bound authorization; an edit invalidates it.
2. Gateway rechecks auth, blocklist, opt-out, duplicate window, follow-up count, credit status and approved bytes before external request.
3. It creates a durable delivery attempt/idempotency key and Gmail draft with a recoverable marker. On known success store message/thread IDs; on timeout or uncertain response, reconcile Gmail before another call. Do not assume failed network response means Gmail did not send.
4. Success moves to `sent` once and schedules future draft *eligibility*, not automatic sending. Failure leaves a visible retry/review state.

## Reply, follow-up, opt-out and bounce

- Any inbound reply linked to the thread immediately cancels future follow-up eligibility, regardless of classification; uncertain labels require manual review.
- Interested/interview replies generate a proposed response and optional free/busy suggestions. Owner approves any reply or invite.
- “Not now” stops this sequence. A future check-in requires a new action and explicit approval under O06. “Do not contact” blocks permanently unless the person explicitly requests otherwise and the owner records it. A bounce invalidates that address; do not retry it or an equivalent guessed pattern.
- If no reply, create a follow-up draft about day 5 and, if still eligible, day 12. Every follow-up rechecks the stop condition and gets its own approval. Stop after two.

## Failure and manual paths

A source failure skips that source, not the whole run. AI exhaustion stops new calls; saved work remains. Expired Gmail auth blocks send and asks for reconnection. When Gmail or reply access is absent, owner may copy an approved draft manually, but the system must not claim that it tracked or sent it; owner enters the manual event and thread details. Duplicate/opt-out checks remain visible. Source: System Design §§5–9; Goals §§3,5; Templates T1–T7; Playbook §§2,5.
