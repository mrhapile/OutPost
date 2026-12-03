# Feature matrix

All entries are **planned, not implemented**. Phase mapping follows Feature Book pp.1–4. Each feature is gated by `02-product-requirements.md`.

| # | Feature / phase | Input → output | Dependency and acceptance |
| --- | --- | --- | --- |
| 1 | Public job collector / P1 | Approved feeds → sourced opportunities | Registry; polls on schedule, fresh items and duplicates handled. |
| 2 | Startup signal watcher / P3 | Public launch/funding/hiring signals → inferred lead | Provenance; never labelled vacancy. |
| 3 | Gmail job-alert reader / P2 | Read-only labelled alerts → sourced opportunities | OAuth read; no whole-inbox extraction or duplicate job. |
| 4 | Year-1 fit score / P1 | Post + preferences → 1–5 with reasons | Profile; 3+ years/seniority prefilter and override. |
| 5 | Company research / P1 | Public pages → short source-linked dossier | Cache ≤30 days; no unsupported company claim. |
| 6 | Contact finder / P1 | Public company sources → named contacts or empty | Evidence; guesses labelled and not sendable by default. |
| 7 | Email drafter / P1 | Verified facts + dossier → ≤120-word draft | Two company facts and one profile fact; truth checks. |
| 8 | Quality checker / P1 | Draft + evidence → pass/fail/reason | Two rewrite tries; invalid drafts never queue as ready. |
| 9 | Resume tailor / P3 | Verified facts + role → one-page PDF | No invented or stale claims. |
| 10 | Approval queue / P1 | Valid drafts → owner decision | Edit/reject/later/approve; approval is not sending in P1. |
| 11 | Spending meter/caps / P1 | Provider usage → ledger and alerts | Preflight hard cap, 50/80/95/100% notices. |
| 12 | Audit/blocklist / P1 | Events and owner blocks → immutable trail/deny | Block prevents drafting and sending; agents cannot rewrite log. |
| 13 | Pipeline board / P2 | Opportunity and message events → stage view | Stage transitions derive from records, manual notes allowed. |
| 14 | Reply reader / P2 | Inbound thread → label and review | Any reply cancels follow-ups; uncertainty goes to human. |
| 15 | Follow-up planner / P2 | Sent thread with no reply → day-5/day-12 draft | ≤2, individually approved, recheck immediately before send. |
| 16 | Calendar booking / P2 | Confirmed interview + free/busy → suggestions | Owner approves exact invite before creation. |
| 17 | Interview coach / P3 | Confirmed interview + dossier/profile → prep pack | No invented interview facts or claims. |
| 18 | Skill-gap advisor / P3 | Role requirements + recorded outcomes → suggestions | Distinguish observed gap from inference; no invented rejection reason. |
| 19 | Weekly review / P3 | Logged events → rates, quality, cost report | Defined denominators in `22-metrics-and-review.md`. |

Phase 4 is an operational polish phase in MVP Scope, not an extra feature in the 19-item book. Sources: Feature Book §§Find–Grow; MVP §§3,6.

Features 4–8 are bounded stages in the deterministic pipeline defined in `15-api-and-job-contracts.md`. They are not autonomous agents with tool access or authority to change workflow state. Feature 5 company research and feature 6 contact finding may run concurrently after company identity is normalized; drafting and checking wait for both results.

## Owner-requested lead enhancements (2026-12-02)

These extend the original 19-feature map without renumbering its PDF features. Phase 1 must expose a verified application path, role-linked outreach contact where available, a relative fit/priority tier with evidence and uncertainty, and listed stipend or `not disclosed`; see `25-lead-ranking-and-compensation.md`. Phase 2 tracks manually recorded applications alongside approved outreach. A separate future Phase 5 may explore B2C/B2B freelance problem-led prospecting under `26-freelance-expansion.md`. Neither promise is implemented.
