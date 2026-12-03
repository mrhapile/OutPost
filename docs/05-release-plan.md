# Release plan

Status: planning targets, not a schedule commitment. Phase exit requires test evidence and owner review of unresolved decisions. The deterministic orchestrator and bounded-worker design is fixed by A01 and specified in `15-api-and-job-contracts.md`. Nothing deploys automatically from a documentation change.

| Phase | Build and dependency | Exit demonstration | Blocking decision |
| --- | --- | --- | --- |
| 0 / Check | Collect profile and preferences; verify provider credit, quotas, keys, source access; 25-job benchmark under ₹50 test cap | Recorded model calls, cost, provenance, 25/25 schema-valid outputs, zero fabricated facts; score usability separately under O07 | O02–O03, O08–O09 |
| 1 / Core | Tables, public feeds, verified apply paths, fit/priority tiers, compensation evidence, four AI tasks, dossier/contact research, quality gate, approval UI, audit/ledger | About 10 real sourced jobs/day if supply exists; ≥80% drafts usable in a review sample; accurate apply/contact/stipend states; no send credentials required | Goals and score preferences |
| 2 / Mail and tracking | Gmail draft and approved gateway, reply detection, follow-ups, pipeline, job-alert reader, calendar suggestion | Exact approval only, no duplicate send under retry, any reply cancels pending follow-ups, explicit opt-out blocks, no money charged | O03, O09 and provider scopes; O04–O07 policy accepted |
| 3 / Growth | Inferred signals, resume PDF, interview prep, skill-gap advisor, weekly report | Signal status explicit; resumes and prep have zero unsupported claims | Data availability and owner choice |
| 4 / Polish | Briefings, tuned spend, reliability, optional scale | Daily runs and alerts demonstrate stable operation | Current provider terms |
| 5 / Future freelance track | Separate problem-led B2C/B2B client discovery, scope and consent to be designed later | No inferred private need or auto-contact; source-linked problems | Owner service/portfolio/market decisions |

The PDFs suggest Week 1 for Phase 0, Weeks 2–3 for Phase 1, Weeks 4–5 for Phase 2, Weeks 6–8 for Phase 3; treat these as estimates. Build a reversible migration for every schema change, feature-flag sending, and keep manual tracking available if an integration fails. Disable scheduling or send gateway on incident, retain audit data, reconcile unknown Gmail outcomes before retry. Source: MVP §6; Playbook §§1,7; System Design §§8–12.

For package-level sequencing and gates, see [the detailed phase plan](24-phase-by-phase-build-plan.md).
