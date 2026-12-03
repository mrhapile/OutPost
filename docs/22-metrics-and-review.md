# Metrics and weekly review

Metric definitions avoid misleading small-sample percentages. Every dashboard value shows time window, numerator/denominator, source and `unverified` when incomplete. Data can lag Gmail or provider billing.

| Metric | Definition | PDF target / interpretation |
| --- | --- | --- |
| Approved without edit | Drafts approved in original QA-passed version ÷ all reviewed drafts, weekly | ≥50% and rising; operational quality, distinct from Phase 1 “usable”. |
| Phase 1 usable draft | Sampled drafts a human judges safe/relevant with at most minor edit ÷ all sampled drafts | ≥80% for phase exit; define rubric and reviewer before measurement. |
| Cold reply rate | Unique cold-contact threads with any human reply ÷ delivered cold first emails in cohort, after observation window | ≥5% aim; referrals separate. Exclude bounces and report them separately. |
| Approval rate | Approved drafts ÷ reviewed drafts for period | 70–90% is fatigue signal, not a safety threshold. |
| Cost/opportunity | Reconciled provider spend ÷ valid sourced opportunities advanced in period | ≤₹0.30 aim, currency/rate noted. |
| Cost/interview | Reconciled spend ÷ confirmed interviews attributable to outreach | Trend; undefined with zero interviews. |
| Duplicate or unapproved sends | Count of verified external sends violating R01/R05 | Always 0; any one triggers incident. |
| Made-up facts found | Count of output claims lacking evidence, in reviewed sample and sent messages separately | Always 0; sample size shown. |
| Source/run health | Successful polls/runs ÷ scheduled attempts, counts by adapter | Alert after two failed runs or 0 source items for three days. |
| Apply-path coverage | Leads with a verified direct role link ÷ confirmed vacancy leads; separately count careers-page-only and no-path | Data completeness; no invented links. |
| Stipend disclosure | Leads with employer-stated amount/currency/period ÷ confirmed vacancy leads | Missing is `not disclosed`, not zero. |
| Contact availability | Leads with a role-relevant publicly evidenced contact/address ÷ confirmed vacancy leads | Separate named contact from sendable address; no guess inflation. |
| Application progress | Owner-recorded applications, interviews and offers by cohort ÷ recorded applications | Manual tracking, not inferred from clicking a link. |
| Outreach progress | Approved delivered first emails, replies, interviews by cohort and lead tier | Show denominators and observation window; never label reply rate “acceptance chance”. |

Sunday review (~20 minutes): inspect safety counters and sent/approved reconciliation, replies, sample drafts, source health, credit ledger and new verified profile facts; adjust blocklist and record failures as tests. A 12% founder reply or 3% posted-job reply in the PDF is illustrative, not observed performance. Source: Playbook §§3,6; System Design §11; Feature Book #19.
