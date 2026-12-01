# Approval and send safety

This is the critical Phase 2 boundary. The owner approves each exact sender account, recipient address, subject, body, action type, draft version and any attachments. Canonical byte serialization and a SHA-256 digest bind those fields; store owner ID, approval time, digest and policy version in an immutable approval event. Editing any bound field creates a new version and requires reapproval. An approval is not consent to send future follow-ups or replies.

## Gateway contract

Only the gateway holds Gmail send scope. It accepts a draft ID and approval ID, never arbitrary AI text. In one database transaction it validates ownership, approved digest/version, QA evidence freshness, sender scope, recipient eligibility, blocklist/opt-out/reply state, rolling 30-day same-role/contact guard, follow-up count, spending/operational pause, and an unused action key. It creates a unique delivery attempt and reserves that key. Because Gmail and Postgres cannot share an atomic transaction, a timeout leaves `send_unknown`, which must be reconciled against Gmail draft/message/thread IDs or a unique marker before a retry. Never blindly repeat the send call. A unique DB constraint alone cannot prove that Gmail was sent only once.

Checks run **again immediately before** the external action. If an inbound reply arrives concurrently, the follow-up must be cancelled or put into manual review; define serialization and race fixtures before launch. If an opt-out or block arrives, sending fails closed. Approval must not silently expire into permission for a changed role, address or content. A manual send is logged separately and never reported as a gateway send.

The PDF proposes `role + contact + date`; that is inadequate for rolling 30 days. O04 must specify canonical contact/role identity and locking semantics before Phase 2. O03/O05/O06 are also blockers. No send activation until fake Gmail tests show no unapproved or duplicate sends across crashes, retries and races. Source: Goals §3; System Design §§5,6,9,10; MVP §§4–5.
