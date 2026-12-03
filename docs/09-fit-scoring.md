# First-year fit scoring

Phase 1. Inputs: normalized opportunity plus confirmed preferences from `03-profile-facts-and-preferences.md`; output: score 1–5, explanations, matched skills, gaps, hard-filter reasons, model/prompt version and cited job spans. Do not score from invented defaults.

## Deterministic prefilter

Drop before an AI call if the post asks for 3+ years or says senior, staff, lead, manager or director, **unless** it also explicitly says intern, student or founder's office. Record both matched terms and exception; ambiguous phrasing goes to review rather than silent exclusion. Filter geographic, hours, start-date and stipend conflicts only when confirmed preferences and explicit job requirements exist. Unknown requirement remains unknown.

| Score | Interpretation | Action |
| --- | --- | --- |
| 5 | Internship/fresher role and skills align | Research and draft. |
| 4 | Plausible role with one specific gap | Draft honestly mentioning learning plan; owner can override. |
| 3 | Stretch or insufficient evidence | Visible, no automatic draft. |
| 2 | Major mismatch | Hidden with reason. |
| 1 | Senior/wrong field or disqualifying hard requirement | Hidden with reason. |

The fit triage worker is one bounded stage in the deterministic pipeline defined in `15-api-and-job-contracts.md`; it cannot select tools or advance workflow state. Its output is typed and versioned. Score 4–5 drafts are still blocked if company/contact facts are missing. An owner override records who, why, when and original score; it never overrides fabricated claims or explicit opt-outs. Test fixtures include 4+ years senior, “student founder's office”, remote-only vs Pune-only, role missing experience requirement, ambiguous part-time hours, skill gap, and inferred signal. Source: Goals §5; Feature Book #4; System Design §5.

## Relative chance-to-progress presentation

The owner wants to prioritize leads with a larger or smaller chance of progressing. Present an explainable tier (`strong fit`, `possible`, `stretch`, `ineligible`, `insufficient evidence`) based on confirmed eligibility, skill match, location, availability and post freshness. Keep evidence confidence and contact availability separate. Do **not** invent numerical acceptance probabilities or treat a reply as an offer. Calibrate any future probabilities only against enough recorded outcomes with cohort size and uncertainty. See `25-lead-ranking-and-compensation.md`.
