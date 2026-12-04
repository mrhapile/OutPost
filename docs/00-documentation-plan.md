# OutPost documentation plan

**Status: 27 specification documents drafted; owner review and critical decisions pending.** This is the documentation set before product implementation. The existence of a file does not mean its open decisions are accepted or its proposed integrations are verified.

## Purpose and authority

Convert the six source PDFs into one testable specification covering discovery, fit scoring, research, drafting, approval, sending, and tracking. Keep real user facts separate from illustrative examples. The Goals and Rules Sheet says its hard rules override conflicting features. Accepted entries in the decision log resolve remaining ambiguity; product requirements own the canonical rule wording; other docs link to it.

## Markdown files and coverage

| Order | File | Required content | Primary PDF sources |
| --- | --- | --- | --- |
| 1 | `01-decision-log.md` | Decisions, assumptions, open questions, alternatives, dates, affected documents, contradiction register | All six |
| 2 | `02-product-requirements.md` | Goal, users, success measures, non-goals, hard rules, phase scope, measurable acceptance | Goals, MVP, Feature Book |
| 3 | `03-profile-facts-and-preferences.md` | Evidence-backed profile claims, update rules, unanswered targets, availability, sender, stipend, blocklist | Goals, Templates, Playbook |
| 4 | `04-feature-matrix.md` | All 19 features, phases, dependencies, inputs/outputs, acceptance, planned vs implemented status | Feature Book, MVP |
| 5 | `05-release-plan.md` | Phases 0–4, sequence, milestones, exit gates, demo evidence, rollback | MVP, Playbook |
| 6 | `06-user-workflows.md` | Discovery, review/edit/reapprove, send, replies, follow-ups, opt-out, bounce, interviews | Goals, System Design, Templates |
| 7 | `07-state-machines.md` | Opportunity, draft, approval, contact, thread and follow-up states; valid transitions and retries | System Design, Goals, Templates |
| 8 | `08-source-ingestion.md` | Feed adapters, cadence, freshness, normalization, provenance, access boundaries, deduplication, errors | Feature Book, System Design, MVP |
| 9 | `09-fit-scoring.md` | First-year filter and 1–5 rubric, boundary cases, overrides, benchmark fixtures | Goals, Feature Book |
| 10 | `10-research-and-contacts.md` | Linked company facts, cache, contact identity, guessed-email policy, empty results | Feature Book, Templates |
| 11 | `11-drafting-and-quality.md` | Variables, length and subject rules, fact checks, quality gate, rewrites, manual review | Templates, Feature Book, Goals |
| 12 | `12-approval-and-send-safety.md` | Exact-text/recipient approval, reapproval, authorization, transaction and idempotency boundaries, duplicate and opt-out guard | Goals, System Design, MVP |
| 13 | `13-replies-followups-calendar.md` | Reply categories, stop conditions, two follow-ups, review, booking and permissions | Feature Book, Templates, Playbook |
| 14 | `14-data-model.md` | Eight source tables plus owner-accepted approval/delivery records, keys, constraints, relationships, retention and migrations | MVP, Templates, System Design |
| 15 | `15-api-and-job-contracts.md` | Canonical deterministic pipeline architecture, bounded worker roles, dependency graph, contracts, endpoints, auth, failures, checkpoints and versioning | System Design, MVP, Templates |
| 16 | `16-ai-and-cost-controls.md` | Prompt contracts, routing, token caps, retries, fallbacks, ledger, budget stop, benchmark | System Design, Goals, MVP |
| 17 | `17-security-privacy-compliance.md` | Trust boundaries, least privilege, row policies, OAuth scopes, secrets, privacy, opt-outs, deletion | Goals, System Design, MVP |
| 18 | `18-deployment-and-operations.md` | Environments, cron, recovery, backups, alerts, incident runbooks | System Design, Playbook, MVP |
| 19 | `19-test-and-acceptance-plan.md` | Unit, integration, fake-provider E2E, race/failure injection, 25-job test, phase gates | System Design, Goals, MVP |
| 20 | `20-ui-spec.md` | Queue, edit/approve/reject/later, pipeline, evidence, meter, accessibility, empty/error states | Feature Book, MVP, Playbook |
| 21 | `21-outreach-content.md` | Templates T1–T7, substitutions, explicitly illustrative samples, response drafts, checklist | Templates, Playbook |
| 22 | `22-metrics-and-review.md` | Definitions, denominators, targets, collection methods for quality, replies, cost and safety | Playbook, System Design |
| 23 | `23-source-traceability.md` | Each PDF requirement/feature mapped to canonical doc and test, exclusions/conflicts recorded | All six |
| 24 | `24-phase-by-phase-build-plan.md` | Phase work packages, dependencies, exit demonstrations and stop conditions | MVP, Playbook |
| 25 | `25-lead-ranking-and-compensation.md` | Owner-requested apply paths, contact relevance, relative fit and stipend presentation | Owner request |
| 26 | `26-freelance-expansion.md` | Future evidence-based freelance client discovery and separate pipeline | Owner request |
| 27 | `27-build-checklist.md` | Execution checklist for phases 0–4, gates, deliverables, evidence and first work sequence | 24-phase plan and accepted decisions |

The PDFs need not be copied into Git. The traceability map will identify titles and page/section references.

## Writing order

1. **Foundation:** 01–05. Capture unresolved choices and verified profile facts.
2. **Behavior:** 06–13 and 21. Resolve edge cases before implementation contracts.
3. **Architecture:** 14–18 and 20. Verify time-sensitive platform and provider claims.
4. **Evidence:** 19, 22, 23. Test every hard rule, reconcile all six PDFs.

## Open decisions discovered in the PDFs

Tracked individually in `01-decision-log.md` as O01–O12 and P01–P07. The list below is a quick review index.

- Confirm the intended owner. PDFs name Akash Anand. Confirm actual sender, profile facts, targets, hours, dates, stipend, weekly cap and blocklist.
- A `role + contact + date` key cannot enforce a 30-day no-duplicate window. Define identity and database constraint.
- Any reply stops follow-ups, yet the `not now` template offers to check in later. Define the boundary for a newly approved outreach cycle.
- Eight tables do not explicitly define approval identity, approved content hash, or send idempotency and recovery after a Gmail timeout.
- Clarify the policy and evidence needed for guessed email addresses against the no-invented-address rule.
- A 98% JSON-valid threshold over 25 jobs means 25/25. Keep it or choose a larger sample.
- Separate Phase 1 review from Phase 2 Gmail sending, reply reader, job alerts and calendar features where diagrams combine them.
- Verify credit expiry, model/provider availability, free tiers, GitHub Student Pack, billing currency and the ₹0 cash interpretation.
- Resolve local mode-600 key-file advice versus keychain/hosted secret settings.
- Reconcile the Phase 1 target of 80% usable drafts with the weekly target of 50%+ approved without edits.

## Documentation gate before product code

- All 23 core specification files contain substantive, consistent content, not headings alone.
- Every hard rule has one canonical definition, an enforcement point, and a negative test.
- User-specific claims are evidenced or visibly absent; PDF examples are never treated as real facts.
- Critical approval, sending, opt-out, duplicate, and spending decisions are accepted. Remaining questions have owners and phase boundaries.
- Schemas, workflows, UI and acceptance tests agree.
- The traceability matrix covers all six PDFs, including deliberate omissions and conflicts.
- The owner reviews the resulting scope and critical decisions.

Current gate status: the original 23 core specifications and owner-requested additions exist; references affected by A01 were reviewed in this revision. The gate is **not yet passed**: owner preferences/profile claims, provider validation, and critical outreach decisions remain open. This gate confirms documentation readiness, not working software.

## 2026-12-02 owner additions

The original 23-file PDF conversion is complete as a draft. `24-phase-by-phase-build-plan.md` details the work packages. `25-lead-ranking-and-compensation.md` and `26-freelance-expansion.md` capture the owner’s new internship lead requirements and future client-discovery scope. These additions do not imply implementation or a verified acceptance probability.

## 2026-12-04 architecture update

The owner accepted decision A01 in `01-decision-log.md`: one deterministic persisted orchestrator; bounded typed AI workers; code-owned retrieval, policy, state, budgets and delivery; parallel company/contact research only after company identity is fixed. After reviewing the Phase 0–1 research report, the owner also accepted A03: plain Python for the current fixed workflow, without LangChain or LangGraph. The canonical contract is `15-api-and-job-contracts.md`; affected workflows, schema, AI controls, security, operations, acceptance cases and build plan link back to it. Node is pinned to `26.13.1` after the research report identified the security patch. These are specification changes only. No product implementation has begun and the documentation gate remains open.
