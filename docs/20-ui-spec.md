# Owner interface specification

Phase 1: authenticated approval page. Phase 2: pipeline and mail actions. Every view is scoped to the owner. The UI makes uncertainty and provenance visible, not just a polished draft.

| Screen | Required display/actions | Empty/error/accessibility behavior |
| --- | --- | --- |
| Opportunity list | Title, company, source URL/date, confirmed vacancy vs inferred signal, score/reasons, status, filters | No matching jobs explains source health and active filters. Keyboard and screen-reader labels. |
| Research detail | Two or more company facts with source links/timestamps, contact role and address provenance | Missing/stale evidence blocks ready status, with reason. |
| Approval queue | Exact sender/recipient/subject/body, profile fact IDs, QA result, edit/approve/reject/later; show count and deadline | Never approve a failed QA, blocked contact or unresolved placeholder. Stale version conflict prompts reload. |
| Send confirmation (P2) | Bound exact action, account, address, message version, risks, final approval status | Unknown/failed outcome shown distinctly; no misleading “sent” badge. |
| Pipeline (P2) | Found/drafted/sent/replied/interview/offer/closed with event history and notes | Manual stages distinguish observed vs user-entered events. |
| Usage and audit | Credit currency, current verified balance/spend, caps, alerts, run/source health, sent-vs-approved reconciliation | If cost data stale, show `unverified`; do not show false ₹0 certainty. |
| Calendar suggestion (P2) | 2–3 free slots with timezone, participants and exact invitation preview | No free slots or expired permission returns manual choice. |

All destructive/suppressing actions have clear confirmation and audit. Editing a draft shows that existing approval is invalidated; disabled buttons explain why. No raw secrets in page source. Mobile width, keyboard-only review, focus order, contrast, validation messages and non-color status labels are acceptance checks. Review should allow a small daily queue in about five minutes without hiding evidence. Source: Feature Book #10–13, #16; MVP §§1,5; Playbook §§2,8.
