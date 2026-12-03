# Deployment and runbooks

Proposed topology from System Design: GitHub Actions scheduled Python runner, Supabase Postgres in a suitable region, Next.js approval UI on Vercel, Gmail/Calendar OAuth and routed AI providers. The runner is the sole deterministic orchestrator; bounded worker calls are not independent services with their own authority. Postgres run/stage rows are the source of truth for checkpointing and leases. The PDF cites free-tier sizes/minutes and Mumbai region; these require current account verification in Phase 0. State is in the database, so a sleeping Mac does not stop scheduled work, but platform outages and paused free projects can. See `15-api-and-job-contracts.md` for the canonical execution graph.

## Environments and rollout

Separate local/test/production credentials and databases. CI runs schema, unit and fake-provider end-to-end tests; production migration needs backup/rollback instructions and verified row policies. Cron is best-effort; record run ID, graph version, stage status/attempts, source health, cost and errors. Prevent overlapping runs with a database lease and bounded expiry. Persist each completed stage before starting dependent stages; independent company/contact research may run concurrently. Send gateway remains feature-flagged off until Phase 2 gates pass. No secrets in repo, CI output or logs. Rotate secrets quarterly as proposed, or immediately on compromise.

### Phase 0 local preparation decision

Owner approved A02 on 2026-12-04: use Next.js for the owner UI, Python for the runner and Supabase for database/auth during local preparation. Vercel and GitHub Actions remain candidate deployment services, not connected accounts or approved production targets. No provider, Gmail, Calendar, database, or source credentials are configured.

Initial runtime targets are Node.js `26.13.0` and Python `3.14.10`, the LTS/maintenance releases selected for this scaffold. User reports Node `26.13.0` installed. Their Python installation attempt failed because uv could not locate Python `3.14.10`; the next step is upgrading the Homebrew-managed uv, then retrying. The local Codex shell separately reports older runtime versions. Next.js documents a Node.js minimum of 20.9. The user-created Next.js scaffold is present at `apps/web/`; its `package.json` pins Next.js `16.5.0` and React `19.3.1`, and `package-lock.json` was generated. Use npm's lockfile for the web package and uv's `uv.lock` for the Python runner when its project manifest is added. A package registry metadata request from the Codex shell did not return; the user-side scaffold command succeeded. Recheck runtime patches and hosted compatibility before deployment. No app build, lint, test, or external connection has been run.

Local workspace boundaries are `apps/web/`, `runner/`, `supabase/migrations/`, `contracts/`, and `fixtures/`. `.env*`, virtual environments, dependency directories, build output, and local platform state are ignored by Git; `.env.example` contains no credential values. Migrations will be named and paired with rollback notes when a schema is approved. No SQL migration or external connection is part of this scaffold. See `27-build-checklist.md` for package status.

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

## Phase 0 public documentation checks

Checked 2026-12-04. These findings are a preliminary public-doc review only. They do not confirm the owner's account, settings, project region, payment configuration, quotas remaining, student credits, or permission to call any provider. Recheck before activation. Phase 0 checklist progress is tracked in `27-build-checklist.md`.

| Candidate | Publicly documented finding | Limit / consequence | Status |
| --- | --- | --- | --- |
| Greenhouse Job Board API | The official API documents `GET /v1/boards/{board_token}/jobs`; full descriptions can be requested with `content=true`. Only the application submission endpoint requires Basic Auth. Requests may be rate limited. | Covers only a company's Greenhouse public board when its board token is known; it is not a universal job search API. Use read-only GET only. Direct-apply URLs and role identity still need validation. | Candidate source; not selected. No adapter call made. |
| Supabase Free | Pricing page lists $0, 500 MB database per project, 5 GB egress and project pausing after one week of inactivity; automatic backups and point-in-time recovery are not included. | Public quota is not account availability or a guarantee against restriction; free-project pause and missing backups affect reliability. Confirm intended account/region and backup approach. | Candidate database/auth service; not account-verified or selected. |
| Vercel Hobby | Pricing page lists Hobby at $0/month and says Hobby accounts are limited to usage caps; additional usage cannot be purchased on Hobby. Pricing is in USD and excludes applicable taxes. | Confirm plan eligibility and account settings. Do not enable paid upgrade or add a payment method. | Candidate hosting; not account-verified or selected. |
| GitHub Actions | Official billing docs list included usage by plan; public repositories have free standard-runner minutes, while private usage can draw on included quotas and then use configured billing. Linux runner usage is metered against plan allowance. | Confirm repository visibility, account plan, remaining quota, and billing controls. Keep workflow manual until Phase 1 gates. | Candidate runner; not account-verified or selected. |
| OpenAI API | Current official docs describe Structured Outputs using JSON Schema and note that app code must still handle refusals, incomplete responses, API errors, and business rules. Current API prices are published by model and may change. | This establishes a capability, not an approved route. Exact model ID, structured schema compatibility, account billing, data terms, available credits, and spend cap remain unverified. | Candidate only; no model chosen or call made. |

Official references:

- [Greenhouse Job Board API](https://docs.greenhouse.io/job-board)
- [Supabase pricing](https://supabase.com/pricing)
- [Vercel pricing](https://vercel.com/pricing)
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)

**P0.3 conclusion:** Greenhouse is a technically plausible first source candidate, but it is not selected until the owner approves source scope and the role-board coverage is assessed. Public provider documentation does not satisfy account-specific verification. No paid route, key, OAuth scope, scheduled runner, or external action is enabled.
