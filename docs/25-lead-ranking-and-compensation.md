# Internship lead ranking and stipend evidence

Status: owner-requested product requirement, 2026-12-02. Design specification, not a claim that probabilities or stipends are known. Applies to every internship lead in Phase 1. The owner wants a usable application link, an evidenced person/address for cold outreach when available, a relative chance-to-progress assessment, and stipend guidance.

## One lead card

- Company, normalized role, confirmed vacancy or clearly labelled inferred lead, posting date, last verification, source link and **direct application URL**. If the source offers only a careers page, label it `careers page`; if no application path exists, label it `not found` and do not say “apply now”. Check redirects and role consistency before displaying an application action.
- Contact list tied to the *same company and role*: name, role, why relevant to hiring, source URL/date, public email provenance or `address unavailable`. Show a general team inbox separately from a named person. A contact is never invented because a role exists. Cold outreach remains optional and requires exact approval.
- Fit explanation: hard eligibility, skill overlap, location, availability, experience gap, role freshness and any explicitly stated constraints. Show disqualifiers first.
- **Relative opportunity tier:** `strong fit`, `possible`, `stretch`, `ineligible`, or `insufficient evidence`, plus reasons and confidence in the *assessment*. This is a prioritization estimate, not a prediction of acceptance. Do not display a numeric “70% acceptance chance” without a measured, calibrated outcome model and sample size. Contact availability and application ease are separate dimensions; a person to email does not make the job easier to win.
- Compensation: stated stipend/salary from the actual posting with amount, currency, period, location and source; otherwise `not disclosed`. If a comparable market range is later supported by dated, role/location-specific sources, show it as **market context**, never as this employer's minimum. Do not infer a guaranteed minimum stipend from company size or title. Owner's minimum acceptable stipend is a separate preference and is currently unknown.
- Action state: `new`, `saved`, `applied`, `outreach draft`, `sent`, `replied`, `interview`, `offer`, `closed`, with observed/manual provenance. Application remains manual; store the outbound application link and allow owner to record when they applied.

## Ranking and calibration

Start with a transparent, rules-based score using verified owner preferences and sourced listing fields. Keep the existing 1–5 Year-1 fit score; map it to a tier only with explicit reasons. Avoid combining hard eligibility, confidence, and company response likelihood into one opaque number. Sort by eligibility, freshness, fit, evidenced contact availability and owner preference. Missing salary/contact data remains unknown, not a penalty disguised as likelihood. Allow owner override with audit reason.

Once sufficient actual outcomes exist, evaluate whether lead tiers correlate with **response or interview progression** in distinct cohorts; report denominator, window and uncertainty. Do not call reply rate an acceptance probability. Measure application conversion only for applications the owner records. If sample is too small or biased, retain descriptive tiers.

## Acceptance cases

1. Posting offers a direct role URL, salary ₹X/month, named hiring manager with public email: card shows exact links and source/date.
2. Generic careers page but no role link: show `careers page`, no fake apply button.
3. Stipend absent: show `not disclosed`; market context, if any, clearly separated.
4. Contact name without public address: show person and `address unavailable`; no generated guessed address as send-ready.
5. Senior role with 4+ years or role expired: clear ineligibility/staleness reason outranks attractive salary.
6. Two equally suitable posts with unknown compensation: do not fabricate an ordering by predicted acceptance.

Related docs: `02-product-requirements.md`, `08-source-ingestion.md`, `09-fit-scoring.md`, `10-research-and-contacts.md`, `14-data-model.md`, `19-test-and-acceptance-plan.md`, `20-ui-spec.md`, `22-metrics-and-review.md`.
