# Deployment and runbooks

Proposed topology from System Design: GitHub Actions scheduled Python runner, Supabase Postgres in a suitable region, Next.js approval UI on Vercel, Gmail/Calendar OAuth and routed AI providers. The PDF cites free-tier sizes/minutes and Mumbai region; these require current account verification in Phase 0. State is in the database, so a sleeping Mac does not stop scheduled work, but platform outages and paused free projects can.

## Environments and rollout

Separate local/test/production credentials and databases. CI runs schema, unit and fake-provider end-to-end tests; production migration needs backup/rollback instructions and verified row policies. Cron is best-effort; record run ID, start/end, input count, stage counts, source health, cost and errors. Prevent overlapping scheduled runs with a lock/lease and bounded expiry. Send gateway remains feature-flagged off until Phase 2 gates pass. No secrets in repo, CI output or logs. Rotate secrets quarterly as proposed, or immediately on compromise.

## Incident response

| Signal | First action | Recovery |
| --- | --- | --- |
| Feed error or zero for three days | Disable affected source; continue others | Check public endpoint/terms, test adapter, re-enable. |
| AI timeout/429 | Bounded retry, verified free fallback | Pause route after circuit breaker; resume waiting items. |
| Budget cap | Stop new calls, show warning | Reconcile ledger; owner must decide any new budget. |
| Two failed runs | Alert owner, suspend unsafe steps | Resume from saved checkpoints after fix. |
| Gmail 401 | Pause send and reply-dependent follow-ups | Reauthorize scope, reconcile unknown sends and missed replies. |
| Gmail timeout/unknown send | Do not retry blindly | Search marker/IDs, reconcile to sent or explicitly reviewed retry. |
| Suspected duplicate/unapproved send | Disable gateway immediately | Preserve audit/Gmail evidence, contain, notify owner, fix and retest. |
| Opt-out or bounce | Suppress address/contact | Cancel follow-ups, review suppression history. |

Back up database before destructive migrations, test restore, record RPO/RTO after selecting a service, and design recovery for provider/quota changes. Manual review can continue when polling is down; manual sending must not be falsely logged as automated. Source: System Design §§8–11; Playbook §§1,5.
